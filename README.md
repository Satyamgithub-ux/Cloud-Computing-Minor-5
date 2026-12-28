# End-to-End CI/CD Pipeline for React Application

An automated DevOps project that demonstrates the complete CI/CD workflow for building, testing, analyzing, containerizing, and deploying a React application using Jenkins, Docker, SonarQube, Trivy, Kubernetes, and Terraform.

## Project Overview

The main objective of this project is to implement an automated CI/CD pipeline that reduces manual deployment efforts and improves application quality, security, and deployment reliability.

Whenever changes are pushed to the GitHub repository, Jenkins fetches the source code and executes the configured pipeline stages, including dependency installation, code analysis, Docker image creation, security scanning, and publishing the image to Docker Hub.

The application is deployed on a local Kubernetes cluster using Docker Desktop Kubernetes.

## Technologies Used

| Technology | Purpose |
|---|---|
| React + Vite | Frontend application |
| Git & GitHub | Source code management |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| SonarQube | Code quality analysis |
| Trivy | Container vulnerability scanning |
| Kubernetes | Application orchestration |
| Terraform | Infrastructure as Code |
| AWS EKS | Planned cloud deployment |
| AWS CLI | AWS resource management |

## Project Architecture

```text
              Developer
                  |
                  v
              GitHub
                  |
                  v
                Jenkins
                  |
          Source Code Checkout
                  |
                  v
          Install Dependencies
                  |
                  v
              Lint Check
                  |
                  v
           React Build
                  |
                  v
          SonarQube Analysis
                  |
                  v
             Quality Gate
                  |
                  v
             Docker Build
                  |
                  v
             Trivy Scan
                  |
                  v
          Docker Hub Push
                  |
                  v
          Docker Hub Image
                  |
                  v
          Kubernetes Cluster
                  |
                  v
          React Application
```

## Repository Structure

```text
Cloud-Computing-Minor-5/
│
├── react-app/
│   ├── public/
│   ├── src/
│   ├── Dockerfile
│   ├── sonar-project.properties
│   ├── package.json
│   └── package-lock.json
│
├── terraform/
│   ├── provider.tf
│   ├── variables.tf
│   ├── main.tf
│   ├── security_groups.tf
│   ├── iam.tf
│   ├── eks.tf
│   └── outputs.tf
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
├── Jenkinsfile
└── README.md
```

## CI/CD Pipeline Implementation

The Jenkins pipeline is configured through the `Jenkinsfile` and consists of the following stages:

### 1. Checkout

Jenkins retrieves the latest application source code from the GitHub repository.

### 2. Install Dependencies

Installs the required Node.js packages using:

```bash
npm ci
```

### 3. Lint Check

Checks the source code for potential coding issues and formatting problems.

### 4. React Build

Builds the production version of the React application.

```bash
npm run build
```

### 5. SonarQube Analysis

SonarQube analyzes the source code to identify code quality issues and potential bugs.

### 6. Quality Gate

Checks the SonarQube Quality Gate result before allowing the pipeline to continue.

### 7. Docker Build

Creates a Docker image using the application's Dockerfile.

### 8. Trivy Security Scan

Scans the Docker image for known security vulnerabilities, including HIGH and CRITICAL severity findings.

### 9. Docker Hub Push

After the required pipeline stages complete, the Docker image is tagged and pushed to Docker Hub.

**Docker Hub Repository:**

`https://hub.docker.com/r/saxyamdevopsdocker/cloud-react-app`

Example image:

```text
saxyamdevopsdocker/cloud-react-app:13
```

## Docker Implementation

The React application is containerized using a multi-stage Docker build.

The first stage uses Node.js to install dependencies and build the React application.

The second stage uses Nginx to serve the production build.

### Build Docker Image

```bash
cd react-app

docker build -t cloud-react-app .
```

### Run Docker Container

```bash
docker run -d \
  --name cloud-react-container \
  -p 8081:80 \
  cloud-react-app
```

Access the application:

```text
http://localhost:8081
```

## Kubernetes Deployment

The application was successfully deployed using Docker Desktop Kubernetes.

The Kubernetes configuration contains:

- Deployment: Manages application pods and replicas.
- Service: Exposes the application within the Kubernetes cluster and supports external access.
- Ingress: Optional configuration for HTTP routing when an Ingress controller is installed.

### Deploy Application

Navigate to the Kubernetes directory:

```bash
cd kubernetes
```

Apply the deployment:

```bash
kubectl apply -f deployment.yaml
```

Apply the service:

```bash
kubectl apply -f service.yaml
```

### Verify Deployment

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
```

### Access Application

Use port forwarding:

```bash
kubectl port-forward service/cloud-react-service 8081:80
```

Open:

```text
http://localhost:8081
```

The application was verified successfully with an HTTP 200 OK response.

## Kubernetes Scaling

The application was initially deployed with two replicas.

The deployment was scaled to three replicas using:

```bash
kubectl scale deployment cloud-react-app --replicas=3
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

The deployment successfully reached three ready replicas.

## Rolling Restart

A rolling restart was performed to demonstrate Kubernetes pod replacement.

```bash
kubectl rollout restart deployment cloud-react-app
```

Check the rollout:

```bash
kubectl rollout status deployment cloud-react-app
```

## Rollback

Kubernetes rollback functionality was demonstrated by returning the deployment to revision 1.

```bash
kubectl rollout undo deployment cloud-react-app --to-revision=1
```

Verify the rollout:

```bash
kubectl rollout status deployment cloud-react-app
kubectl rollout history deployment cloud-react-app
```

## Terraform Infrastructure

Terraform configuration files were created to provision the AWS infrastructure required for the planned EKS deployment.

The configuration includes:

- Virtual Private Cloud (VPC)
- Public and private subnets
- Internet Gateway
- NAT Gateway
- Route tables
- Security groups
- IAM roles and policies
- Amazon EKS cluster
- Managed Kubernetes node group

Terraform configuration was initialized and validated successfully.

```bash
terraform init
terraform fmt
terraform validate
```

**AWS deployment status:** The EKS infrastructure has not yet been provisioned. AWS API access is currently restricted by an explicit Service Control Policy (SCP) denial affecting the IAM user. Therefore, the AWS EKS deployment remains pending.

The local Kubernetes deployment was completed independently of this AWS restriction.

## Project Results

The following results were achieved during implementation:

| Task | Result |
|---|---|
| GitHub source code integration | Successful |
| Jenkins pipeline execution | Successful |
| React production build | Successful |
| SonarQube integration | Successful |
| Quality Gate stage | Executed successfully |
| Docker image build | Successful |
| Trivy security scan | Executed |
| Docker Hub image push | Successful |
| Local Kubernetes deployment | Successful |
| Two-replica deployment | Successful |
| Scaling to three replicas | Successful |
| Rolling restart | Successful |
| Rollback command | Executed successfully |
| Application connectivity | HTTP 200 OK |
| Terraform validation | Successful |
| AWS EKS provisioning | Pending |

## Future Improvements

- Resolve the AWS account-level SCP restriction.
- Deploy the application to Amazon EKS.
- Configure an NGINX Ingress Controller.
- Integrate automated unit and integration testing.
- Improve vulnerability management by enforcing security scan thresholds.
- Configure monitoring and logging for the Kubernetes deployment.
- Implement automated deployment to the cloud environment.

## Conclusion

This project demonstrates the implementation of an end-to-end CI/CD workflow using modern DevOps tools. Jenkins automates the application build and delivery process, Docker provides containerization, SonarQube and Trivy support code quality and security analysis, and Kubernetes manages application deployment and scaling.

The local Kubernetes deployment, including scaling, rolling restart, rollback testing, and application connectivity verification, was completed successfully. Terraform configuration for AWS infrastructure was also prepared and validated, while the EKS deployment remains pending due to an AWS account-level permission restriction.

Overall, the project provides practical experience with CI/CD automation, containerization, infrastructure as code, and Kubernetes-based application management.

---

**Developed as part of the Cloud Computing Minor Project.**
