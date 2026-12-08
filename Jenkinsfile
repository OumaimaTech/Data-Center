pipeline {
    agent {
        docker {
            // Image officielle contenant PHP 8 + Composer + Git
            image 'composer:2'
        }
    }

    environment {
        // Dossier de cache Composer accessible en écriture dans le conteneur
        COMPOSER_HOME = '/tmp/composer'
    }

    stages {
        stage('Checkout') {
            steps {
                // clean the directory
                sh "rm -rf *"
                // Checkout the Git repository
                sh "git clone https://github.com/OumaimaTech/Data-Center.git"
            }
        }

        stage('Install') {
            steps {
                dir('Data-Center') {
                    sh 'php -v'
                    // Installer les dépendances PHP (équivalent de mvn package pour Java)
                    sh 'composer install --no-interaction --prefer-dist --no-progress'
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    def currentDir = pwd()
                    echo "Current directory: ${currentDir}"

                    dir('Data-Center') {
                        // Configuration de l'application
                        sh 'cp .env.example .env'
                        sh 'php artisan key:generate --force'
                        // Base de données SQLite
                        sh 'touch database/database.sqlite'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                dir('Data-Center') {
                    // Vérifier la syntaxe de tous les fichiers PHP
                    sh '''
                        for f in $(find app routes config database -name "*.php"); do
                            php -l "$f" > /dev/null || exit 1
                        done
                        echo "Syntaxe PHP OK"
                    '''
                    // Créer les tables et insérer les données de test
                    sh 'php artisan migrate --force --seed'
                    // Vérifier que les routes se chargent
                    sh 'php artisan route:list'
                }
            }
        }

        stage('Run') {
            steps {
                dir('Data-Center') {
                    // Démarrer l'application et vérifier qu'elle répond
                    sh '''
                        php artisan serve --host=127.0.0.1 --port=8000 > serve.log 2>&1 &
                        SERVER_PID=$!
                        sleep 5
                        wget -q -O /dev/null http://127.0.0.1:8000/
                        echo "Page d'accueil OK"
                        wget -q -O /dev/null http://127.0.0.1:8000/login
                        echo "Page login OK"
                        kill $SERVER_PID
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline Data-Center réussi !'
        }
        failure {
            echo 'Le pipeline a échoué, regardez les logs de l\'étape en rouge.'
        }
    }
}
