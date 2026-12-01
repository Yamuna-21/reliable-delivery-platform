Reliable Delivery Platform

A DevOps portfolio project demonstrating automated CI/CD, containerized deployment, security scanning, application monitoring, and email alerting.

Project Overview

This project automates the build, test, security scanning, and deployment of a Spring Boot application using Jenkins and Docker. Prometheus collects application metrics, while Grafana provides monitoring dashboards and email alerts.

Technology Stack

- Application: Java, Spring Boot, Maven
- Version Control: Git, GitHub
- CI/CD: Jenkins, Jenkinsfile, Groovy
- Containerization: Docker, Docker Compose
- Security: Trivy
- Monitoring: Prometheus, Grafana
- Notifications: Gmail SMTP

Architecture

1. Developer pushes code to GitHub.
2. Jenkins detects repository changes through SCM polling.
3. Jenkins checks out the source code.
4. Maven runs unit tests and packages the application.
5. Docker builds the application image.
6. Trivy scans the image for security vulnerabilities.
7. Jenkins validates the candidate deployment.
8. The application is deployed locally.
9. Smoke tests verify application health.
10. Prometheus collects metrics and Grafana displays dashboards.
11. Grafana sends email notifications when configured alert conditions are met.

CI/CD Pipeline Stages

- Checkout
- Unit Tests
- Package
- Build Container
- Container Security Scan
- Deploy Locally
- Smoke Test

The pipeline includes security scanning and deployment validation.

Monitoring and Alerting

Prometheus and Grafana provide visibility into:

- HTTP request rate
- 95th percentile response latency
- JVM heap memory usage
- Application availability
- Application CPU usage

Grafana includes an Application Down Alert with Gmail email notifications.

Running the Project

Clone the repository:

bash
git clone https://github.com/Yamuna-21/reliable-delivery-platform.git
cd reliable-delivery-platform

Start the application and monitoring services:

bash
docker compose up --build -d


Check running containers:

bash
docker ps


Check application health:

bash
curl http://localhost:8080/actuator/health

Local Access

 Service			  URL 

 Application 		 http://localhost:8080 
 Application Health 	 http://localhost:8080/actuator/health 
 Jenkins 		 http://localhost:8081 
 Prometheus 		 http://localhost:9090 
 Grafana 		 http://localhost:3000 

Key Project Highlights

- Implemented an automated Jenkins CI/CD pipeline.
- Integrated Docker for containerized application deployment.
- Integrated Trivy security scanning into the pipeline.
- Implemented candidate deployment validation and rollback handling.
- Configured Prometheus application monitoring.
- Created Grafana dashboards and application availability alerts.
- Configured Gmail SMTP notifications for Grafana alerts.
- Automated GitHub change detection through Jenkins SCM polling.

Security Notes

- Keep credentials and `.env` files out of GitHub.
- Use environment variables for sensitive configuration.
- Do not commit Gmail App Passwords, tokens, or other secrets.

Author

Yamuna Yarrabotula

GitHub: https://github.com/Yamuna-21
