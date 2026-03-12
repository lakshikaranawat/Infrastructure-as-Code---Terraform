# Terraform AWS Multi-Region EC2 Deployment

This project uses **Terraform** to provision infrastructure on **AWS** in multiple regions.

## What this code does

* Configures multiple AWS providers for different regions.
* Launches two EC2 instances:

  * One in **us-east-1 (Northern Virginia)**.
  * One in **us-east-2 (Ohio)**.
* Uses provider aliases to manage resources in different regions.
* Allocates Elastic IPs for both instances.
* Associates each Elastic IP with its respective EC2 instance.

## Resources Created

* 2 EC2 Instances (t2.micro)
* 2 Elastic IP addresses
* Elastic IP association with EC2 instances

## Technologies Used

* Terraform
* AWS EC2
* AWS Elastic IP

## Purpose of the Project

This project demonstrates how to:

* Use multiple provider configurations in Terraform
* Deploy infrastructure across multiple AWS regions
* Manage Elastic IP allocation and association using Terraform
provider "aws" {
  region = "us-east-1"
}

# Code
provider "aws" {
        alias = "NV"
        access_key = var.aws_access_key
        secret_key = var.aws_secret_key
        region = "us-east-1"
}
provider "aws" {
        alias = "ohio"
        access_key = var.aws_access_key
        secret_key = var.aws_secret_key
        region = "us-east-2"
}

resource "aws_instance" "assignment_2"{
        tags = {
             Name = "hello-virginia"
        }
        provider = aws.NV
        ami = "ami-0030e4319cbf4dbf2"
        instance_type = "t2.micro"
        key_name = "jenkinskeypair"
        security_groups = ["default"]
}

resource "aws_instance" "assignment_3"{
        tags = {
             Name = "hello-ohio"
        }
        provider = aws.ohio
        ami = "ami-0503ed50b531cc445"
        instance_type = "t2.micro"
        key_name = "ohiokeypair"
        security_groups = ["default"]
}
resource "aws_eip" "eip_NV" {
         provider = aws.NV
}
resource "aws_eip" "eip_ohio" {
        provider = aws.ohio
}

resource "aws_eip_association" "eip_assoc_NV" {
   provider = aws.NV
   instance_id = aws_instance.assignment_2.id
   allocation_id = aws_eip.eip_NV.id
}
resource "aws_eip_association" "eip_assoc_ohio" {
   provider = aws.ohio
   instance_id = aws_instance.assignment_3.id
   allocation_id = aws_eip.eip_ohio.id
}
