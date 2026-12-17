# Terraform AWS Web Server

A DevOps practice project: Terraform code for an EC2 instance running Nginx in `ap-south-1`, with a security group that allows HTTP.

GitHub Actions checks formatting and validates the code on every push. **The pipeline does not deploy anything to AWS.**

## Deploy (needs an AWS account; may cost money)

```bash
terraform init
terraform plan
terraform apply
terraform destroy   # remove everything when done
```
