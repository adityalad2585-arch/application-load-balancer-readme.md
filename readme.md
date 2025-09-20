## 📖 Introduction

# This project shows how to use an Application Load Balancer (ALB) in AWS to share traffic between multiple EC2 instances. It helps keep the website available, reliable, and scalable.
##
## ✅ Prerequisites

* Six virtual machines/instances (Linux recommended).

* Web server installed (Apache with unique test pages.

* Security rules: allow HTTP (80), optional HTTPS (443)and restricted SSH (22).

* Application Load Balancer with listener on HTTP:80 (HTTPS optional) and health checks.

* Tools for testing: browser, curl, or wget
  
##

## 1. Launch Multiple EC2 Instances

Create and configure EC2 instances with required security groups.
##

<img width="1918" height="864" alt="Screenshot (28)" src="https://github.com/user-attachments/assets/8a667021-7178-45d3-8d79-1ddd154912e7" />


##

## 2. Add User Data (Advanced Details in EC2 Launch Instance)

<img width="1852" height="851" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/18489e77-cf57-40ae-a667-8dc46c7653b5" />


##

<img width="1849" height="851" alt="Screenshot (31)" src="https://github.com/user-attachments/assets/ea9e1cfa-ca8c-407e-8b6a-61fafd1eb8fb" />

##

<img width="1849" height="851" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/b3096d7e-eb42-49d6-8818-e8f778384bf5" />

##

# 3. Create and Select Target Groups for Load Balancer

##

<img width="1904" height="856" alt="Screenshot (19)" src="https://github.com/user-attachments/assets/7f4b1c75-25dc-43f4-a675-ff3cd4e0fffb" />

##

## 4. AWS ALB Listener and Rules Configuration

<img width="1916" height="866" alt="Screenshot (33)" src="https://github.com/user-attachments/assets/6363c903-6d68-4eba-a11b-cfe412c59a25" />

##

## 5. If you copy the DNS name of your Application Load Balancer (ALB) and paste it into the Chrome browser’s address bar, it will try to open your application through the load balancer.

<img width="1918" height="870" alt="Screenshot (34)" src="https://github.com/user-attachments/assets/47749783-9938-411f-bdf6-9d21dcbd2ad4" />

##

## Default EC2 instance homepage (internal IP)

<img width="1729" height="916" alt="Screenshot (22)" src="https://github.com/user-attachments/assets/6e92d390-a110-4ded-a964-3c4c533dbc3e" />


##

<img width="1710" height="948" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/a6b91ad9-1585-4376-96be-63e225f05f4a" />


##

## Laptop Page –  EC2 instance (Internal IP)

<img width="1680" height="957" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/5e597958-75ab-4b7d-8069-a542b617989a" />

##

<img width="1734" height="954" alt="Screenshot (25)" src="https://github.com/user-attachments/assets/b8c362d6-8953-4de3-9116-e3218bd0604e" />


##

## Mobile Page – EC2 Instance Internal IP

<img width="1729" height="919" alt="Screenshot (26)" src="https://github.com/user-attachments/assets/3208866e-ee94-4ef2-b2de-e7faf69886a2" />

##

<img width="1697" height="976" alt="Screenshot (27)" src="https://github.com/user-attachments/assets/3cc2fda1-a7da-498f-9250-f022149a437b" />

## summary

# This project shows how to use an AWS Load Balancer to share website traffic between several EC2 servers. Each server runs a web page, and the load balancer sends visitors to them in turn. This makes the website more available, stable, and easy to grow.
