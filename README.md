# CI/CD Pipeline using Jenkins, Maven, Docker & Amazon EKS

## Overview
This project demonstrates the implementation of an automated CI/CD pipeline for a Java web application using Jenkins, Maven, SonarQube, Nexus Repository Manager, Docker, Docker Hub and Kubernetes on Amazon EKS.
The objective is to automate the application delivery process, starting from source code retrieval and build execution to code quality analysis, artifact management, container image publishing and Kubernetes deployment.

## Architecture Diagram

![CI/CD Architecture](project2.png)

### Technologies Used

- **Cloud:** AWS EC2, Amazon EKS, IAM
- **CI/CD:** Jenkins
- **Build Tool:** Maven
- **Version Control:** Git, GitHub
- **Code Quality:** SonarQube
- **Artifact Repository:** Nexus Repository Manager 3
- **Containerization:** Docker, Docker Hub
- **Container Orchestration:** Kubernetes
- **Command-Line Tools:** AWS CLI, kubectl, eksctl
- **Application Server:** Apache Tomcat

### Pipeline Workflow

GitHub → Jenkins → Maven Build → SonarQube Analysis → Nexus Artifact Upload → Docker Image Build → Docker Hub Push → Kubernetes Deployment on Amazon EKS

---

## Implementation

This section describes the infrastructure and tool configuration required to implement the CI/CD pipeline.

### 1. Create EKS Management Host

Launch an Ubuntu EC2 instance (`t2.micro`) to manage the Amazon EKS cluster.

Install the required tools.

**Install kubectl**

Install a kubectl version compatible with your EKS cluster. The following is the version-pinned command from the original setup notes:

```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --client
```

**Install AWS CLI**

```bash
sudo apt update
sudo apt install unzip -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

aws --version
```

**Install eksctl**

```bash
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

### 2. Configure IAM Role

Create an IAM role with the EC2 use case and attach it to:

- EKS Management Host
- Jenkins Server

The IAM role provides the AWS permissions required to manage EKS resources.

**Security consideration:** Use least-privilege IAM permissions instead of granting `AdministratorAccess`. Configure the required EKS cluster access permissions separately.

### 3. Create Amazon EKS Cluster

Create the Kubernetes cluster using `eksctl`.

```bash
eksctl create cluster \
  --name adi-cluster \
  --region ap-south-1 \
  --node-type t2.medium \
  --zones ap-south-1a,ap-south-1b
```

Verify the cluster nodes:

```bash
kubectl get nodes
```

Cluster creation may take several minutes.

### 4. Set Up Jenkins Server

Launch an Ubuntu EC2 instance (`t2.medium`) for Jenkins.

Allow access to Jenkins through port `8080` in the EC2 security group. Restrict access to trusted IP addresses.

**Install Java 17**

```bash
sudo apt update
sudo apt install fontconfig openjdk-17-jre -y
java -version
```

**Install Jenkins**

```bash
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install jenkins -y
```

**Start and enable Jenkins**

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Retrieve the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open Jenkins in a browser:

```text
http://<JENKINS-PUBLIC-IP>:8080
```

Complete the initial setup, create the administrator account and install the required plugins.

### 5. Configure Maven in Jenkins

Navigate to:

`Manage Jenkins → Tools → Maven Installations → Add Maven`

Configure the Maven installation with the name:

`Maven-3.9.9`

This allows Jenkins pipelines to use the configured Maven installation.

### 6. Install and Configure Docker

Install Docker on the Jenkins server:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

Allow the Jenkins service account to access Docker:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify Docker:

```bash
sudo docker version
```

**Security note:** Membership in the Docker group provides highly privileged access to the host.

### 7. Install AWS CLI on Jenkins Server

Install AWS CLI so Jenkins can communicate with AWS services.

```bash
sudo apt install unzip -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

aws --version
```

Configure Jenkins with an appropriate IAM role for AWS access.

### 8. Install kubectl on Jenkins Server

Install a kubectl version compatible with the EKS cluster.

Verify the installation:

```bash
kubectl version --client
```

### 9. Configure Jenkins Access to EKS

Configure AWS credentials and EKS access for the Jenkins service account.

Generate the cluster configuration using AWS CLI:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name <your-eks-cluster-name>
```

Ensure that the Jenkins service account has the required EKS cluster permissions.

Verify connectivity:

```bash
kubectl get nodes
```

**Note:** Prefer an IAM role and properly configured EKS access permissions. Avoid copying a personal user's kubeconfig file into Jenkins.

### 10. Configure Jenkins CI/CD Pipeline

Create a Jenkins Pipeline job and connect it to the GitHub repository.

Configure the pipeline to execute the following stages:

| Stage | Description |
|---|---|
| Clone Repo | Retrieve application source code from GitHub |
| Maven Build | Compile the application and generate the WAR artifact |
| Docker Image | Build a Docker image containing the application |
| Kubernetes Deployment | Deploy the application to Amazon EKS |

### Jenkins Pipeline

![Jenkins Stage View](jenkinsbuild.png)

The Jenkins pipeline automates the application build, containerization, image publishing and Kubernetes deployment process.

### 11. Access the Deployed Application

Deploy the application to Amazon EKS
Once the Jenkins CI/CD pipeline completes successfully, Jenkins applies the Kubernetes Deployment and Service manifests to the EKS cluster.

The following files are used:
kubernetes/deploy.yml

Deployment configuration

The deployment.yaml file defines the application deployment.
- Deployment name: maven-web-app
- Replicas: 2
- Container port: 8080
- Container image: alphanov/mavenwebapp (substituted by the Jenkins pipeline)

The Deployment creates two application Pods in the Kubernetes cluster. 

Service configuration

The service.yaml file exposes the application outside the Kubernetes cluster.
- Service type: LoadBalancer
- Service port: 80
- Target port: 8080
- Service name: maven-web-app

The LoadBalancer forwards incoming HTTP traffic on port 80 to the application running on port 8080 inside the Pods. 

Verify the Kubernetes deployment
Connect to the Jenkins server through MobaXterm and execute the following commands.

Check running Pods: kubectl get pods
Check Kubernetes Services: kubectl get svc
Wait until the LoadBalancer Service displays an external address under EXTERNAL-IP.

Retrieve the LoadBalancer DNS
1. Open the AWS Management Console.
2. Navigate to EC2 → Load Balancers.
3. Locate the LoadBalancer created for the Kubernetes Service.
4. Copy its DNS name.
5. Verify that the LoadBalancer is active and its security configuration permits HTTP traffic on port 80.

Access the application

Open the LoadBalancer DNS name in your browser

Terminate the EC2 instances if they are no longer required.
Also check for remaining AWS resources such as:

- Load Balancers
- NAT Gateways
- EBS Volumes
- Network Interfaces
- Security Groups

This helps prevent unnecessary AWS charges.
