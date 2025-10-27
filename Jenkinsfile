pipeline {
    agent any

    stages {
        stage('Run Ansible Playbook') {
            steps {
                echo "Running Ansible playbook..."
                // Run your playbook on the same EC2 instance where Jenkins is installed
                sh '''
                ansible-playbook -i /home/ubuntu/ansible/host.ini /home/ubuntu/ansible/install_docker_and_create_file.yml
                '''
            }
        }
    }
}
