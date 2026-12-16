// Пайплайн раскатки микросервисов через Ansible (лабораторная работа № 4)
pipeline {
    agent any

    options {
        timestamps()
        ansiColor('xterm')
    }

    stages {
        stage('Подготовка окружения') {
            // функциональность 3 ЛР, п. 3.2.1 и 3.2.2: установка Docker + клонирование репозиториев
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'hosts',
                        tags: 'docker,clone',
                        credentialsId: 'node-ssh',
                        vaultCredentialsId: 'ansible-vault-pass',
                        disableHostKeyChecking: true,
                        colorized: true
                    )
                }
            }
        }

        stage('Запуск приложений') {
            // функциональность 3 ЛР, п. 3.2.3: запуск микросервисов через docker compose
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'hosts',
                        tags: 'start',
                        credentialsId: 'node-ssh',
                        vaultCredentialsId: 'ansible-vault-pass',
                        disableHostKeyChecking: true,
                        colorized: true
                    )
                }
            }
        }
    }

    post {
        success {
            echo 'Микросервисы развёрнуты и запущены: frontend доступен на порту 8080 удалённой ноды'
        }
        failure {
            echo 'Ошибка раскатки, подробности смотрите в логе сборки'
        }
    }
}
