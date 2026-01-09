# ECS Monitoring Automation Setup

This directory contains a reusable Terraform module to deploy **Prometheus** and **Grafana** on **AWS ECS Fargate**.

## Prerequisites
- Terraform installed
- A wrapper AWS VPC (ID and subnets needed)

## How to use

1. Initialize Terraform:
   ```bash
   terraform init
   ```

2. Create a `terraform.tfvars` file with your specific network configuration:
   ```hcl
   vpc_id             = "vpc-xxxxxxxx"
   private_subnet_ids = ["subnet-xxxx", "subnet-yyyy"]
   public_subnet_ids  = ["subnet-aaaa", "subnet-bbbb"]
   # Optional
   # grafana_admin_password = "your-secure-password"
   ```

3. Deploy:
   ```bash
   terraform apply
   ```

## Customizing Prometheus & Monitoring Multiple Containers
To monitor multiple application containers dynamically (e.g., microservices), the best practice on ECS Fargate is to use **AWS Cloud Map (Service Discovery)**.

1.  **Enable Service Discovery** for your application services in ECS (creates a private DNS, e.g., `myapp.local`).
2.  Update `custom-prometheus/prometheus.yml` to use `dns_sd_configs`:
    ```yaml
    - job_name: 'my-microservice'
      dns_sd_configs:
        - names: ['myapp.local']
          type: 'A'
          port: 8080
    ```
3.  **Build and Push**:
    ```bash
    cd custom-prometheus
    docker build -t your-repo/custom-prometheus:v1 .
    docker push your-repo/custom-prometheus:v1
    ```
4.  Update the `prometheus_image` variable in `terraform.tfvars` or pass it to `deploy.ps1`.

## Architecture
- **ECS Cluster**: Dedicated Fargate cluster.
- **ALB**: Application Load Balancer exposing Prometheus on port 9090 and Grafana on port 3000.
- **Security Groups**: Tight rules allowing access only via ALB.
