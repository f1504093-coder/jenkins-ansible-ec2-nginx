# Automated AWS EC2 Provisioning and Nginx Deployment

A GitHub push triggers a Jenkins pipeline, which runs Ansible
to create an EC2 instance and install Nginx on it.

## Tools
Jenkins, Ansible, GitHub, AWS EC2, Nginx

## Flow
GitHub push → Webhook → Jenkins → Ansible → EC2 → Nginx

## Files
- `Jenkinsfile`: pipeline stages
- `playbook.yml`: EC2 creation and Nginx setup

## How to Run
1. Install Jenkins and Ansible on a server.
2. Give the server AWS permissions using an IAM role.
3. Create a Jenkins pipeline job from this repository.
4. Add a GitHub webhook and push a commit.

## Challenges I Faced
- Jenkins script errors
- YAML formatting issues
- IAM permissions for Ansible
Build trigger: Poll SCM (every 2 minutes)
