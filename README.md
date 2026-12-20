# AWS Three-Tier Web Application Deployment

A three-tier web application deployed on Amazon Web Services (AWS), using EC2, Application Load Balancers, Apache, Flask, and Amazon RDS MySQL.

## Project Overview

This project demonstrates the deployment of a web application using a three-tier architecture on AWS.

The application uses a frontend web server, a backend application server, and a relational database. The components communicate through load balancers and private network connectivity.

## Architecture

![AWS Architecture](Architecture.png)

### Architecture Flow

1. Users access the application through the Frontend Application Load Balancer.
2. The Frontend ALB routes traffic to the Web Server.
3. Apache serves the frontend application.
4. Apache reverse proxy forwards API requests to the Backend ALB.
5. The Backend ALB routes requests to the Flask application running on the App Server.
6. Flask communicates with Amazon RDS MySQL to retrieve application data.
7. The response is returned to the frontend.

## AWS Services and Technologies

- Amazon VPC
- Public and Private Subnets
- Amazon EC2
- Application Load Balancer (ALB)
- Amazon RDS MySQL
- Security Groups
- Apache HTTP Server
- Python Flask
- HTML, CSS and JavaScript
- Linux and SSH


## Key Implementation Details

- Deployed separate EC2 instances for frontend and backend workloads.
- Configured Apache to serve frontend files.
- Configured Apache reverse proxy to forward API requests.
- Deployed a Python Flask backend.
- Connected the Flask application to Amazon RDS MySQL.
- Configured Application Load Balancers for frontend and backend traffic.
- Tested communication between the application tiers.

## Learning Outcomes

- Understanding AWS three-tier architecture.
- Working with VPC networking and security groups.
- Deploying applications on EC2.
- Configuring Application Load Balancers.
- Setting up Apache reverse proxy.
- Building backend APIs using Flask.
- Connecting Python applications to Amazon RDS MySQL.

## Original Learning Reference

This project was built while following an external tutorial and using its associated source code as a learning reference. AWS infrastructure setup, deployment, configuration, testing, and troubleshooting were performed as part of my hands-on implementation.

**Original tutorial/source:**[ (https://github.com/Iam-mithran/LWM-3TierArchitecture/blob/master/README.md)](https://github.com/Iam-mithran/LWM-3TierArchitecture/blob/master/README.md)

## Author

Mohithram Maruthi N R

GitHub: https://github.com/MohithramMaruthi
