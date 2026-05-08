# Cytora Hello World AWS Lambda

Simple serverless HTTP API built using:
- AWS Lambda
- API Gateway (HTTP API)
- Terraform
- GitHub Actions

---

# Architecture

Client -> API Gateway -> Lambda

---

# Endpoint

## Request

```http
GET /hello
```

## Response

```json
{
  "message": "hello world"
}
```

---

# Project Structure

```text
hello-world-aws/
├── app/
│   └── handler.py
│
├── terraform/
│   ├── main.tf
│   ├── provider.tf
│   ├── variables.tf
│   ├── outputs.tf
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── README.md
└── .gitignore
```

---

# Requirements

- Terraform >= 1.5
- AWS CLI
- AWS account
- GitHub repository secrets configured

---

# AWS Configuration

Configure AWS credentials locally:

```bash
aws configure
```

Provide:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (`us-east-1`)
- Output format (`json`)

---

# Local Deployment

```bash
cd terraform

terraform init
terraform plan
terraform apply
```

After deployment Terraform outputs:

```bash
api_url = https://xxxxx.execute-api.us-east-1.amazonaws.com/hello
```

Test the endpoint:

```bash
curl https://xxxxx.execute-api.us-east-1.amazonaws.com/hello
```

Expected response:

```json
{
  "message": "hello world"
}
```

---

# Destroy Infrastructure

```bash
cd terraform

terraform destroy
```

---

# CI/CD Pipeline

GitHub Actions workflow automatically runs on pushes to `main`.

Pipeline stages:
1. Terraform format check
2. Terraform validation
3. Terraform plan
4. Manual approval
5. Terraform apply

---

# GitHub Actions Setup

Configure the following GitHub repository secrets:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

---

# Manual Approval Workflow

Deployment uses a protected GitHub Environment named:

```text
production
```

`terraform apply` executes only after:
- `terraform plan` completes successfully
- manual approval is granted in GitHub Actions

