# DevOps Demo — GitHub + Docker + Jenkins + Kubernetes

This is a minimal **Spring Boot** app to demonstrate a CI/CD pipeline:
- Build with **Maven**
- Dockerize and push to **Docker Hub**
- Deploy to **Kubernetes**
- Automated by **Jenkins** using the provided `Jenkinsfile`

## Quick start (local)

1. Build locally:
   ```bash
   mvn clean package -DskipTests
   ```
2. Build Docker image:
   ```bash
   docker build -t yourdockerhubusername/devops-demo:latest .
   ```
3. Push to Docker Hub:
   ```bash
   docker push yourdockerhubusername/devops-demo:latest
   ```
4. Start a local Kubernetes cluster (minikube):
   ```bash
   minikube start
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   minikube service devops-demo-service
   ```

## Jenkins setup highlights
- Install required plugins: Git, Pipeline, Docker Pipeline, Kubernetes CLI
- Add a secret text credential `dockerhub-token` containing your Docker Hub password/token.
- Update `Jenkinsfile` environment.DOCKERHUB with your Docker Hub username.
- Ensure Jenkins agents have Docker and kubectl (or use Kubernetes plugin + agents).

## Notes
- Replace `yourdockerhubusername` placeholders with your Docker Hub username.
- The pipeline tags images with the Jenkins build number and also pushes `latest`.
# devops-demo1
