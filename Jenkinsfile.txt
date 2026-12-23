
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
    }

    stages {

        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                powershell '''
                    $requiredFiles = @(
                        "index.html",
                        "style.css",
                        "script.js"
                    )

                    foreach ($file in $requiredFiles) {
                        if (!(Test-Path $file)) {
                            throw "Required file missing: $file"
                        }
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Online Food Delivery|Food Delivery Application") {
                        throw "Application heading not found"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Required food menu items are missing"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application ZIP package'

                powershell '''
                    if (Test-Path "food-delivery.zip") {
                        Remove-Item "food-delivery.zip" -Force
                    }

                    Compress-Archive `
                        -Path "index.html","style.css","script.js" `
                        -DestinationPath "food-delivery.zip" `
                        -Force

                    Write-Host "Application package created successfully"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging directory'

                powershell '''
                    New-Item -ItemType Directory `
                        -Path $env:STAGING_DIR `
                        -Force | Out-Null

                    Get-ChildItem -Path $env:STAGING_DIR -Force `
                        -ErrorAction SilentlyContinue |
                        Remove-Item -Recurse -Force

                    Expand-Archive `
                        -Path "food-delivery.zip" `
                        -DestinationPath $env:STAGING_DIR `
                        -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Verifying staging deployment'

                powershell '''
                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "index.html not found in staging"
                    }

                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Staging application verification failed"
                    }

                    foreach ($file in @("style.css", "script.js")) {
                        $path = Join-Path $env:STAGING_DIR $file

                        if (!(Test-Path $path)) {
                            throw "Deployed file missing: $file"
                        }
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }

        failure {
            echo 'FAILURE: Check Console Output for the error.'
        }
    }
}
