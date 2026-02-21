# azure-infrastructure-networking-lab

# Azure Infrastructure & Networking Implementation Lab

## 📖 Project Overview

This project demonstrates hands-on implementation of core Microsoft Azure infrastructure and networking concepts. The lab focuses on designing secure cloud networking, deploying virtual machines, enabling private communication between networks, and practicing high availability architecture.

---

## 🎯 Objectives

* Provision and configure Azure Virtual Networks and subnets
* Implement Network Security Groups (NSG) for secure access
* Deploy and manage Azure Virtual Machines
* Configure VNet Peering for private connectivity
* Understand high availability and fault tolerance concepts

---

## 🏗️ Architecture Components

### 1. Virtual Network Setup

* Created Azure Virtual Network with address space `10.0.0.0/16`
* Configured subnet `10.0.1.0/24`
* Applied Network Security Group rules to allow SSH and HTTP access

---

### 2. Virtual Machine Deployment

* Deployed Linux (Ubuntu) Virtual Machine
* Installed Apache web server
* Hosted a sample web application
* Secured VM by removing public IP and enabling private access

---

### 3. VNet Peering Implementation

* Created two VNets with non-overlapping address ranges
* Configured bidirectional peering between VNets
* Verified private communication between VMs

---

### 4. High Availability Architecture (Conceptual)

* Designed multi-tier architecture:

  * Web Tier
  * Application Tier
  * Database Tier
* Planned Load Balancer integration for traffic distribution

---

## 🔐 Security Implementations

* Network Security Groups for traffic control
* Private IP-based communication
* Removal of public exposure for production-level security

---

## 🛠️ Tools & Services Used

* Microsoft Azure Portal
* Azure Virtual Network
* Azure Virtual Machines
* Network Security Groups
* VNet Peering
* Apache Web Server

---

## 📊 Key Learnings

* Azure networking fundamentals
* Cloud security best practices
* Infrastructure deployment workflow
* High availability design concepts
* Troubleshooting connectivity issues

---

## 🚀 Future Improvements

* Implement Azure Load Balancer
* Deploy Application Gateway
* Add Azure Bastion for secure access
* Automate deployment using Terraform

---

## 👩‍💻 Author

**Shreya Hiremath**
Aspiring Azure Cloud Engineer
