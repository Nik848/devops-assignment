# DevOps Lab: CI/CD Pipeline Implementation

**Author:** Nikhil Kumar  
**Environment:** Ubuntu 24.04 LTS (via WSL 2 on Windows), Visual Studio Code  
**Tools Used:** Git, GitHub, Jenkins, Bash  

## Objective
To install and configure required DevOps tools, create and manage a repository, and implement a working Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins and GitHub.

---

## Part 1: Environment Setup & Tool Installation

### 1. System Update and Tool Installations
The host environment was updated, and the necessary version control and Java runtime environments were installed.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git -y
git --version
```

### 2. Jenkins Installation
Java 17 was installed as a prerequisite for Jenkins. Jenkins was then installed via its official Debian repository.

```bash
# Install Java
sudo apt install fontconfig openjdk-17-jre -y
java -version

# Add Jenkins Key and Repository
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install and Start Jenkins
sudo apt update
sudo apt install jenkins -y
sudo systemctl enable --now jenkins
systemctl status jenkins
```

---

## Part 2: Project Initialization & Version Control

### 1. Unlocking Jenkins
Retrieved the initial administrator password from the WSL file system to unlock the Jenkins web interface at `http://localhost:8080`.

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### 2. Repository Configuration
A local directory was initialized with Git and configured.

```bash
git config --global user.name "Nikhil Kumar"
git config --global user.email "nikhil@example.com"
mkdir devops-assignment
cd devops-assignment
git init
```

### 3. Application & Jenkinsfile Creation
Created a dummy bash application and the declarative `Jenkinsfile` for the pipeline.

**`app.sh`**
```bash
#!/bin/bash
echo "Application is running successfully!"
```

**`Jenkinsfile`**
```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'chmod +x app.sh'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh './app.sh'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                echo 'Deployment successful!'
            }
        }
    }
}
```

---

## Part 3: Troubleshooting & GitHub Integration

### Observation 1: Resolving WSL Dubious Ownership
When attempting to stage files via the Windows Git executable mapped to the WSL directory, a "dubious ownership" error was triggered due to Linux/Windows permission mismatches.
**Resolution:** Added an exception for the directory using the Git global config.
```bash
git config --global --add safe.directory '%(prefix)///wsl.localhost/Ubuntu/home/nikhil/devops-assignment'
```
*Screenshot Reference: `image_77518a.png` (Showing dubious ownership error)*

### Observation 2: Branch Naming Conflict (`master` vs `main`)
Git defaulted the local branch to `master`, resulting in an `error: src refspec main does not match any` when attempting to push to GitHub's default `main` branch.
**Resolution:** Renamed the local branch to match the remote standard.
```bash
git branch -M main
git remote add origin https://github.com/Nik848/devops-assignment.git
git push -u origin main
```

---

## Part 4: Jenkins Pipeline Configuration & Execution

### 1. Pipeline Setup
Configured Jenkins to pull the pipeline definition directly from GitHub.
*   **Definition:** Pipeline script from SCM
*   **SCM:** Git
*   **Repository URL:** `https://github.com/Nik848/devops-assignment.git`
*   **Branch Specifier:** `*/main`
*   **Script Path:** `Jenkinsfile`


### 2. Execution & Results
Triggered the build process manually via the Jenkins dashboard. The pipeline successfully checked out the code, made the script executable, ran the dummy tests, and completed the deployment stage.

---
**End of Document**