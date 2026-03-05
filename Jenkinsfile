pipeline {
    agent {
        docker {
            image 'docker:20.10'
            args '--privileged -v /var/run/docker.sock:/var/run/docker.sock'
        }
    }
    
    stages {
        stage('Prueba Simple') {
            steps {
                sh '''
                    echo "🐳 Docker Version:"
                    docker --version
                    echo "🔍 Probando conexión a Nexus..."
                    curl -s http://nexus:8081/service/rest/v1/status | jq '.' || echo "Nexus no accesible"
                    echo "✅ Entorno listo!"
                '''
            }
        }
    }

}
