# Terraform: Automating Your Infrastructure

[![Terraform](https://img.shields.io/badge/IaC-Terraform-purple.svg)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange.svg)](https://aws.amazon.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Terraform: Automating Your Infrastructure** is a practical and theoretical guide for building, managing, and automating cloud infrastructure using Terraform and AWS.

## 📋 About the Project

This project provides examples, case studies, and best practices for implementing Infrastructure as Code (IaC) with Terraform, focusing on automation, scalability, and security. The content includes:

- Introduction to Infrastructure as Code and Terraform
- Design principles for scalable and maintainable infrastructure
- Integration examples with AWS (EC2, S3, IAM, VPC, Lambda, etc.)
- Automation strategies, monitoring, and security best practices
- Testing and validation of infrastructure

> **Note:** This material is intended exclusively for study and reference purposes. It is not recommended for direct use in production environments without proper adaptation and validation.

## 🏗️ Project Architecture

The project follows modular and reusable infrastructure principles:

```
┌─────────────────────────────┐
│         Terraform           │
└─────────────────────────────┘
            │
┌─────────────────────────────┐
│         AWS Services        │
└─────────────────────────────┘
            │
┌─────────────────────────────┐
│      Monitoring & IaC       │
└─────────────────────────────┘
```

## 📁 Directory Structure

```
Terraform-automatizando-sua-infraestrutura/
├── modules/           # Reusable Terraform modules
├── environments/      # Environment-specific configs (dev, prod)
├── scripts/           # Automation scripts
├── docs/              # Documentation and diagrams
└── main.tf            # Main Terraform configuration
```

## 🛠️ Technologies and Services

- **Terraform**
- **AWS (EC2, S3, IAM, VPC, Lambda, etc.)**
- **Docker**
- **Shell Scripts**

## 🚀 Installation and Setup

### Prerequisites

- AWS account
- Terraform >= 1.0
- Docker

### 1. Clone the repository

```zsh
git clone https://github.com/seu-usuario/Terraform-automatizando-sua-infraestrutura.git
cd Terraform-automatizando-sua-infraestrutura
```

### 2. Initialize Terraform

```zsh
terraform init
```

### 3. Apply the infrastructure

```zsh
terraform apply
```

### 4. Destroy the infrastructure (if needed)

```zsh
terraform destroy
```

## 📚 Example Resources

### EC2 Instance
```hcl
resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

### S3 Bucket
```hcl
resource "aws_s3_bucket" "example" {
  bucket = "terraform-example-bucket"
  acl    = "private"
}
```

## 🧪 Tests

### Validate Terraform configuration
```zsh
terraform validate
```

### Format Terraform files
```zsh
terraform fmt
```

## 📋 Standards and Conventions

- **Modularization**: Use modules for reusable infrastructure
- **Version Control**: Store Terraform state securely
- **Automation**: Use scripts for CI/CD and automation
- **Testing**: Validate and test infrastructure before deployment

### Commit Structure
```
feat: add EC2 module
fix: correct S3 bucket ACL
docs: update documentation
refactor: improve VPC module
```

## 🤝 How to Contribute

1. Fork the project
2. Create a branch for your feature
```zsh
git checkout -b feature/new-feature
```
3. Develop your feature following the standards
4. Run the tests
5. Commit and push
6. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Contact

- **Author**: Diego Rondão
- **LinkedIn**: [Diego Rondão](https://www.linkedin.com/in/diego-rondao/)
- **GitHub**: [@diegorondao](https://github.com/diegorondao)

## 🙏 Acknowledgements

- Terraform Community
- AWS Community Builders
- DevOps and IaC Community
---

**Terraform: Automating Your Infrastructure** - Practical guide and reference for modern cloud automation 🚀
