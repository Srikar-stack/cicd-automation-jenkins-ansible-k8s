Overview

This project demonstrates the implementation of a complete CI/CD pipeline to automate application build, test, and deployment processes. The pipeline integrates multiple DevOps tools to achieve continuous integration and continuous delivery in a cloud-based environment.

🔹 Key Responsibilities
➢ Worked on designing and implementing a CI/CD pipeline to automate build, test, and deployment processes using Git and Jenkins.
➢ Configured Ansible playbooks to automate application deployment and server configuration tasks.
➢ Containerized applications using Docker and deployed them on Kubernetes (EKS) environments.
➢ Monitored pipeline execution, analyzed logs, and supported basic troubleshooting during deployments.

🔹 Tools & Technologies Used
Version Control: Git, GitHub
CI/CD Tool: Jenkins
Configuration Management: Ansible
Containerization: Docker
Orchestration: Kubernetes (AWS EKS)
Infrastructure as Code: Terraform
Cloud Platform: AWS

🔹 Architecture Workflow
Developer pushes code to GitHub
Jenkins pipeline is triggered automatically
Application is built and tested
Docker image is created and pushed to registry
Ansible handles deployment configuration
Application is deployed to Kubernetes (EKS)
Monitoring and logs are used for validation

🔹 Project Structure
PROJECT1/
│── jenkins/        # Jenkins pipeline configurations
│── kubernetes/     # Kubernetes manifests (Deployment, Service, etc.)
│── terraform/      # Infrastructure provisioning (EKS, VPC, etc.)
│── web-app/        # Application source code
│── examples/       # Sample YAML configurations
│── .gitignore

🔹 Features
Automated CI/CD pipeline using Jenkins
Infrastructure provisioning using Terraform
Automated deployment using Ansible
Containerized applications using Docker
Scalable deployment on Kubernetes (EKS)

🔹 Learning Outcomes
Understanding of CI/CD pipeline design and implementation
Hands-on experience with DevOps tools integration
Knowledge of containerization and orchestration
Basic troubleshooting and log analysis skills

🔹 Future Improvements
Add monitoring tools like Prometheus & Grafana
Implement Helm charts for Kubernetes deployments
Add automated testing stages
Improve pipeline security and secrets management

🔹 Author
Srikar T N
