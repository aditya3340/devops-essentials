#!/usr/bin/env groovy

pipeline {
    agent any

    parameters {
        string(name: 'REMOTE_HOST', description: 'Remote server where we need to bootstrap our rke cluster.')
        string(name: 'RKE2_VERSION', description: 'rke2 version needs to be install')
    }

    environment {
        CLUSTER_PRESENT = 'false'
    }

    stages {

        stage('Check remote server reachability') {
            steps {
                sh '''
                    ping -c 2 $REMOTE_HOST >/dev/null 2>&1
                    if [ $? -ne 0 ]; then
                        echo "remote server is unreachable from jenkins host"
                        exit 1
                    fi

                    echo "$REMOTE_HOST is reachable!"
                '''
            }
        }

        stage('Installed RKE2 cluster check') {
            steps {
                echo "Remote login to ${params.REMOTE_HOST}..."

                script {
                        sshagent(credentials: ['remote-ssh-private-key']) {
                        def clusterPresentCheck = sh(script:''' 
                        
                            ssh -o StrictHostKeyChecking=no vagrant@$REMOTE_HOST << EOF

                                if systemctl is-active rke2-server.service; then
                                    echo "true"
                                else
                                    echo "false"
                                fi
EOF
                        ''',
                        returnStdout: true).trim()

                        env.CLUSTER_PRESENT = clusterPresentCheck
                    }
                }
            }
        }

        stage('Installing RKE2 cluster') {

            when {
                expression {
                    return CLUSTER_PRESENT == 'false'
                }
            }
            steps {
                echo "Remote login to ${params.REMOTE_HOST}..."

                sshagent(credentials: ['remote-ssh-private-key']) {
                    sh ''' 
                        ssh -o StrictHostKeyChecking=no vagrant@$REMOTE_HOST << EOF
                            echo "Downloading rke cluster binary"

                            echo "Switching to root for installation of rke cluster"

                            sudo sh -c 'curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=$RKE2_VERSION sh -'

                            sudo systemctl enable rke2-server.service

                            echo "------- starting control plane of cluster -------"

                            sudo systemctl start rke2-server.service
EOF
                    '''
                }
            }
        }

        stage('Setup Binaries') {
            when {
                expression {
                    return CLUSTER_PRESENT == 'false'
                }
            }
            steps {
                echo "Remote login to my remote server ${params.REMOTE_HOST}..."

                sshagent(credentials: ['remote-ssh-private-key']) {
                    sh ''' 
                        ssh -o StrictHostKeyChecking=no vagrant@$REMOTE_HOST << EOF

                            echo "setting binaries path"

                            sudo ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
                            sudo ln -sf /var/lib/rancher/rke2/bin/crictl /usr/local/bin/crictl
                            sudo ln -sf /var/lib/rancher/rke2/bin/ctr /usr/local/bin/ctr

                            echo "setup kubeconfig"
                            mkdir -p ~/.kube
                            sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
                            sudo chown $USER:$USER ~/.kube/config
                            chmod 600 ~/.kube/config
                            export KUBECONFIG=~/.kube/config

                            sudo tee /etc/crictl.yaml << 'CRICTL_EOF'
                            runtime-endpoint: unix:///run/k3s/containerd/containerd.sock
                            image-endpoint: unix:///run/k3s/containerd/containerd.sock
CRICTL_EOF
                            
EOF
                    '''
                }
            }
        }
    }
}