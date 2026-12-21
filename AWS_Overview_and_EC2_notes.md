# Course Overview

## Concepts to Be Learned

1. Website deployment
2. DNS and custom domains
3. Scaling
4. Global deployment
5. Content Delivery Network (CDN)
6. Load balancing
7. Firewall rules
8. Networking: IPs, ports, subnets, internet gateways (IG), and routing
9. Infrastructure as Code (IaC)
10. Managing containers
11. Deploying a full-stack web app
12. Etc.
13. SSL/TLS working

The journey after website development will be covered throughout this course.

---

# Lecture 1: Virtualization

## Topics

1. What is virtualization?
2. What is cloud computing?
3. What is AWS?
4. Working with AWS services:
   - AWS setup lab
   - AWS services such as EC2, S3, RDS, and VPS
   - Route 53, and so on

## 1. Why Do We Need Virtual Machines?

Let's say we have made an application that needs to run on both Windows and Linux. The application works fine on Windows, but how do we run it on Linux?

We could either buy a new machine and set up the application for Linux, or use virtualization to set up a virtual machine on Windows. This can be done with many operating systems.

> Multiple types of operating systems can be set up using virtualization.

**Example:**

```text
MacOS  --- virtualization ---  Windows
Linux  --- virtualization ---  Windows
```

## 2. How Do We Set Up Virtual Machines?

The virtualization layer is set up using a component called a **hypervisor**.

**Hypervisor:** Software that creates and runs virtual machines (VMs).

## 3. How Does a Hypervisor Work?

- VirtualBox shares hardware resources from the host OS.
- It provides a separate set of virtual CPUs, RAM, storage, etc.
- VMs are fully isolated and independent of the host OS.

### Diagram

```text
                         +--------------------------------------+
                         | Virtual Machine 1 (Linux)            |
                         | 2 GB RAM, 20 GB HDD                   |
                         +--------------------------------------+
                                      |
+----------------------+     +------------------+     +----------------------+
| Our Machine          |-----|    Hypervisor    |-----| Virtual Machine 2    |
| 8 GB RAM, 100 GB HDD |     | (e.g. VirtualBox)|     | (macOS)              |
+----------------------+     +------------------+     | 2 GB RAM, 10 GB HDD  |
                                                      +----------------------+
```

The virtual machines need an operating system. We can install an OS such as Linux in a VM. One hypervisor I used in college was Oracle VirtualBox.

## 4. Benefits of VMs

1. We do not need new physical resources to use a different OS.
2. There is less risk of issues affecting the primary OS.
3. We can test applications on different operating systems.

## 5. Types of Virtualization

1. **Type 1 (Bare-metal hypervisor)**
2. **Type 2 (Hosted hypervisor)**

### Type 2: Hosted Hypervisor

What we have discussed so far is a Type 2 (hosted) hypervisor. We use virtualization on our local machine to set up another operating system.

### Type 1: Bare-Metal Hypervisor

A bare-metal hypervisor is installed directly on the hardware. Its job is to create multiple virtual machines and share the hardware resources among them.

- It runs directly on the hardware and manages virtual machines.
- Cloud providers such as AWS and GCP use virtualization infrastructure to provide computing resources.
- These providers have large amounts of hardware resources and share them with customers who rent servers or other cloud resources.

## 6. Virtualization Use Cases

1. Lower cost
2. Reduces:
   - Workload
   - Space requirements
   - Energy consumption
3. Easy backups using snapshots
4. Easy recovery

---

# Lecture 2: Cloud Computing

## 1. What Is Cloud Computing?

Cloud computing is the **on-demand delivery of IT resources over the internet with pay-as-you-go pricing**.

It lets us access computing resources—such as servers, storage, databases, and software—over the internet rather than owning and maintaining physical hardware.

## 2. Cloud Service Providers

There are many cloud service providers:

1. Amazon Web Services (AWS)
2. Microsoft Azure
3. Google Cloud Platform (GCP)
4. IBM Cloud
5. Oracle Cloud
6. Alibaba Cloud
7. DigitalOcean
8. Salesforce
9. VMware Cloud
10. Rackspace Cloud

## 3. Types of Cloud Computing Services

1. Infrastructure as a Service (IaaS)
2. Platform as a Service (PaaS)
3. Software as a Service (SaaS)

### 3.1 Infrastructure as a Service (IaaS)

IaaS contains the basic building blocks for cloud IT. It typically provides access to networking features, computers (virtual or on dedicated hardware), and data storage space.

IaaS gives you the highest level of flexibility and management control over your IT resources. It is most similar to the IT resources with which many IT departments and developers are familiar.

**Example: AWS**

AWS provides the physical and virtualized foundation—data centers, servers, networking cables, storage hardware, and hypervisors—while companies configure the virtual networks, operating systems, access rules, databases, and applications on top of it.

Think of AWS as giving you a massive, guarded building with electricity, fiber cables, and racks of hardware already wired up. You still have to draw your floor plan, put locks on the doors, install your software, and keep your apps updated.

#### What AWS Actually Provides (The Infrastructure)

- **Global Physical Footprint:** Geographic Regions, isolated Availability Zones (separate power/cooling/network data centers), and edge locations for low-latency delivery.
- **Compute Hardware & Virtualization:** Physical servers, CPUs/GPUs, security chips (like the AWS Nitro System), and virtualization layers that let you rent EC2 virtual machines.
- **Storage Systems:** Raw and managed storage backbones—EBS (virtual hard drives attached to servers), S3 (object storage for files/backups), and archival tiers.
- **Core Network Fabric:** High-speed fiber links between data centers, DNS routing (Route 53), CDNs (CloudFront), and load-balancing hardware.
- **Control Planes & APIs:** The console, CLI, SDKs, and infrastructure APIs that let you spin resources up or tear them down on demand.

#### What Companies Actually Set Up (Their Layer)

- **Identity & Access (IAM):** Accounts, roles, multi-factor authentication, and least-privilege permissions so humans and services only touch what they should.
- **Virtual Network Layout (VPC):** IP address ranges, public/private subnets, route tables, NAT/internet gateways, and firewall rules (Security Groups and NACLs).
- **Guest OS & Runtime:** Choosing Linux/Windows images, hardening configs, installing runtimes, and applying OS security patches on EC2 instances.
- **Data & State:** Schemas, backups, encryption keys, retention policies, and database/cache setups (whether self-managed on EC2 or via services like RDS/DynamoDB).
- **Traffic, Scaling & App Code:** Application binaries/containers, load balancers, auto-scaling rules, SSL certificates, and CI/CD pipelines.
- **Observability & FinOps:** Logs, metrics, alarms (CloudWatch), audit trails (CloudTrail), and budget alerts.

### 3.2 Platform as a Service (PaaS)

PaaS removes the need for you to manage the underlying infrastructure (usually hardware and the operating system) and allows you to focus on deploying and managing your applications.

This helps you be more efficient because you do not need to worry about resource procurement, capacity planning, software maintenance, patching, or other undifferentiated heavy lifting involved in running your application.

**Examples: Vercel and Render**

Modern developer-favorite PaaS platforms used heavily today for deploying full-stack web apps, frontend frameworks (like Next.js), and background APIs with zero server setup.

#### How Companies Set Up on PaaS in Practice

1. **Connect the code repository:** Link a GitHub or GitLab repository directly to the PaaS dashboard (e.g., Vercel, Render, or Azure App Service).
2. **Configure environment variables:** Add secret keys (like database passwords or payment gateway API keys) securely in the platform's settings panel.
3. **Attach a managed database:** Click to provision a managed database add-on (like PostgreSQL or Redis) that connects automatically to the app.
4. **Set scaling rules and deploy:** Choose how many app instances to run during normal vs. peak traffic, then push code—the platform automatically builds the container, assigns an SSL certificate, and routes traffic.

### 3.3 Software as a Service (SaaS)

SaaS provides you with a complete product that is run and managed by the service provider. In most cases, people referring to SaaS mean end-user applications (such as web-based email).

With a SaaS offering, you do not have to think about how the service is maintained or how the underlying infrastructure is managed. You only need to think about how you will use the particular software.

## 4. Types of Cloud Deployment

1. **Public Cloud:** A shared cloud environment where multiple users can access services over the internet, like AWS or Azure.
2. **Private Cloud:** A dedicated cloud environment for one organization, offering more control and privacy.
3. **Hybrid Cloud:** A mix of public and private clouds, allowing data and applications to move between them for flexibility.

## 5. Features Commonly Offered by Cloud Providers

1. Compute services
2. Storage services
3. Database services
4. Networking services
5. Container services
6. Machine learning services
7. Identity and Access Management (IAM)
8. Monitoring and logging
9. Content Delivery Network (CDN)
10. Security and compliance tools
11. Data analytics services
12. API management

---

# Lecture 3: Overview of AWS

## AWS IAM Service

**AWS IAM** stands for **AWS Identity and Access Management**.

IAM is a service that helps you securely control access to AWS resources. It allows you to manage users, roles, and permissions to define who can access what within your AWS environment.

### Key Points

- **Free service:** IAM is offered at no additional cost.
- **Global service:** A user created while working in one region can be used to access AWS according to the permissions assigned, regardless of region.
- **Root account:** Created by default; it should not be used for everyday tasks or shared.

### IAM Features

- **Create users:** Create individual user accounts for people who need to access your resources.
- **Assign permissions:** Assign specific permissions to users, groups, or roles to control what actions they can perform on AWS services.
- **Create groups:** Group users together and assign permissions to the group, making management easier. For example, permissions can be given to an entire team at once.
- **Create roles:** Create roles to assign temporary permissions to AWS services or users, especially useful for securely managing permissions across different AWS resources.
- **Define policies:** Create and attach custom policies to define fine-grained permissions for controlling access to AWS resources.
- **Manage federated access:** Integrate with external identity providers (like Active Directory) for centralized management of user access across AWS.

### MFA (Multi-Factor Authentication)

MFA is an extra layer of security that requires users to provide two or more forms of verification, like a password and a code from their phone, to access their accounts.

### Ways of Accessing AWS

1. **AWS Management Console:** Provides a graphical, web-based approach.
2. **AWS CLI:** Provides a command-line, scripting approach.
3. **AWS SDKs and APIs:** Offer programmatic, code-based access, allowing users to integrate AWS directly into their applications.

### AWS IAM Best Practices

- Avoid using the root account except for account setup and tasks that specifically require it.
- Add users to a group and assign permissions to the group.
- Use a password policy or MFA.
- Never share access keys or passwords.
- Audit permissions using the IAM credential report.

---

## AWS EC2 Service

# AWS EC2 — Revision Notes

---

## ☁️ 1. What is AWS EC2?

**AWS EC2 (Elastic Compute Cloud)** is a cloud service providing resizable virtual servers (called **instances**) that allow you to run applications without buying or managing physical hardware.

> **💡 Real-Life Example:**  
> Think of EC2 like renting a car instead of buying one. If you need a vehicle for a weekend trip, you rent it, pay only for the time used, and return it. EC2 lets you rent server computing power in the exact same way.

---

## 🛠️ 2. Key Components You Can Configure

When creating an EC2 instance, you configure the following parameters:

- **Instance Type:** Select the hardware capacity (CPU and RAM).
- **AMI (Amazon Machine Image):** Choose the operating system and base software (Linux, Windows, macOS).
  - *Real-Life Analogy:* Like picking whether your new smartphone comes with Android or iOS.
- **Storage:** Configure the type and size of storage (e.g., EBS volume).
- **Security Groups:** Set up firewall rules controlling inbound and outbound traffic.
- **Key Pair:** Security keys used for secure SSH remote access.
- **Network Settings:** Configure VPC, subnet, and assign public or private IP addresses.
- **IAM Role:** Grant permissions for the instance to access other AWS services safely.
- **User Data:** Provide startup scripts executed automatically when the instance boots.
  - *Real-Life Analogy:* Like configuring a phone to automatically connect to Wi-Fi and open specific apps as soon as it powers on.
- **Elastic IP:** Optionally associate a static public IP address for consistent access.

---

## 🔒 3. Security Groups (Virtual Firewalls)

Security groups act as network firewalls controlling inbound and outbound traffic for your instances.

### Key Properties
- **Region Specific:** Bound to a specific AWS region.
- **Allow Rules Only:** You can specify *Allow* rules, but there are no explicit *Deny* rules.
- **Default Behavior:** All inbound traffic is blocked by default, and all outbound traffic is allowed.
- **Stateful Traffic:** If inbound traffic is allowed on a specific port, the outbound response traffic is automatically allowed.

### Important Network Ports
| Protocol | Port Number | Description |
| :--- | :---: | :--- |
| **HTTP** | `80` | Unencrypted web traffic |
| **HTTPS** | `443` | Encrypted web traffic (SSL/TLS) |
| **SSH** | `22` | Secure remote access to Linux/Unix instances |
| **RDP** | `3389` | Remote Desktop Protocol for Windows access |
| **FTP / SFTP** | `21` / `22` | File Transfer Protocols |
| **MySQL** | `3306` | MySQL database connection |
| **PostgreSQL** | `5432` | PostgreSQL database connection |
| **DNS** | `53` | Domain Name System resolution |

---

## 🖥️ 4. Instance Types & Use Cases

| Workload / Use Case | Recommended Type | Family | Real-Life Analogy |
| :--- | :--- | :--- | :--- |
| **Small Website or Blog** | `t3.micro`, `t3.small` | General Purpose | Compact city car for daily commuting |
| **E-Commerce Application** | `m5.large`, `m5.xlarge` | General Purpose | Delivery van built for regular traffic loads |
| **Real-Time Video Rendering** | `g5.12xlarge`, `g5.24xlarge` | Accelerated Computing | High-performance sports car built for raw speed |
| **In-Memory Analytics DB** | `r6g.16xlarge`, `x2idn.32xlarge` | Memory Optimized | Heavy-duty cargo truck designed for large loads |

---

## 💰 5. EC2 Purchasing Options

| Purchasing Option | Best For | Cost Savings | Commitment | Flexibility |
| :--- | :--- | :---: | :---: | :---: |
| **On-Demand** | Short-term, unpredictable workloads | Standard / High | None | High |
| **Reserved Instances** | Long-term, steady workloads (1–3 years) | Up to 75% off | 1 or 3 years | Low |
| **Spot Instances** | Flexible, fault-tolerant, batch jobs | Up to 90% off | None (Can be interrupted) | Medium |
| **Savings Plans** | Steady workloads needing flexibility | Up to 72% off | 1 or 3 years | High |
| **Dedicated Hosts** | Hardware isolation / compliance | High cost | None | Medium |

### 💡 Quick Purchasing Analogies:
- **On-Demand:** Like taking a taxi — pay by the minute, high flexibility, no commitment.
- **Reserved Instances:** Like signing a 1-year apartment lease — lower monthly price in exchange for a time commitment.
- **Spot Instances:** Like buying last-minute standby airline tickets — huge discount, but subject to cancellation if capacity is needed elsewhere.
