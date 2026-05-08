# WordPress + MySQL Docker Compose Setup

This directory contains a Docker Compose configuration to quickly deploy a WordPress site with a MySQL database.

## Features
- WordPress (latest official image)
- MySQL (latest official image)
- Persistent storage for both WordPress and MySQL
- Easy local development and testing

## Prerequisites
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Usage

1. **Clone the repository:**
   ```sh
   git clone https://github.com/VigneshSarathy26/multi-cloud-microservice-deployment.git
   cd multi-cloud-microservice-deployment/wordpress-mysql
   ```

2. **Start the services:**
   ```sh
   docker-compose up -d
   ```

3. **Access WordPress:**
   - Open your browser and go to [http://localhost:8000](http://localhost:8000)
   - Complete the WordPress installation steps

4. **Stop the services:**
   ```sh
   docker-compose down
   ```

## Data Persistence
- WordPress files and MySQL data are stored in Docker volumes to ensure data is not lost when containers are stopped or recreated.

## Customization
- Edit the `compose.yaml` file to change environment variables, ports, or volumes as needed.

## Troubleshooting
- If you encounter issues, check container logs:
  ```sh
  docker-compose logs
  ```

## License

## Enhancements & Advanced Deployment

### 1. Monitoring with Prometheus & Grafana
Integrate Prometheus and Grafana for performance tracking and visualization:
- Add Prometheus and Grafana services to your `compose.yaml`.
- Configure exporters for MySQL and WordPress metrics.
- Access Grafana dashboards to monitor resource usage and application health.

### 2. Nginx as a Reverse Proxy
Add Nginx to manage incoming traffic and improve security:
- Deploy Nginx as a reverse proxy in front of WordPress.
- Enable SSL termination, rate limiting, and request filtering.
- Update your `compose.yaml` to include an Nginx service and configure it to forward traffic to WordPress.

### 3. Helm Chart for Kubernetes
Automate deployment on Kubernetes clusters using Helm:
- Create a Helm chart that templates WordPress and MySQL deployments, services, and persistent volumes.
- Parameterize values for easy customization (e.g., database credentials, storage size).
- Use `helm install` to deploy on any Kubernetes cluster.

### 4. Kubernetes Deployment Files
Facilitate multi-cloud deployment (AWS, Azure, GCP):
- Provide `Deployment`, `Service`, and `PersistentVolumeClaim` YAML files for both WordPress and MySQL.
- Use cloud-specific storage classes for persistent data.
- Example folder structure:
   - `k8s/aws/wordpress-deployment.yaml`
   - `k8s/azure/wordpress-deployment.yaml`
   - `k8s/gcp/wordpress-deployment.yaml`
- Document any cloud-specific configuration in the respective folders.

---
For detailed instructions and ready-to-use files, see the respective subfolders or request specific templates.

This project is licensed under the MIT License.


Next phrases:

add monitoring tools like Prometheus and Grafana to the setup for better performance tracking and visualization.
add nginx as a reverse proxy to manage incoming traffic and improve security.
helmchart creation for deploying the WordPress and MySQL setup on Kubernetes clusters.
kubernetes deployment files for WordPress and MySQL to facilitate deployment on Kubernetes clusters for aws,azure and gcp.