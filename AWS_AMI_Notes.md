# AWS AMI — Revision Notes
 
---
 
## 📀 1. What is an AWS AMI?
 
An **AMI (Amazon Machine Image)** is a **pre-configured template** that contains everything needed to launch an EC2 instance.
 
It includes:
 
- **Operating system** (e.g., Linux, Windows)
- **Application server** (e.g., Apache, Nginx)
- **Pre-installed software and configurations**
 
With an AMI you can launch new EC2 instances with a **consistent, predefined configuration**. You can also create **custom AMIs** with your own software and settings, so you can replicate an environment quickly.
 
> **💡 Real-Life Example:**  
> Think of an AMI like a **Windows installation DVD / a phone's factory-reset image**. Or even better, like a **cake mould**. Once you have the perfect mould (AMI), you can bake 100 identical cakes (EC2 instances) in minutes without mixing the batter again.
 
> **💡 Another Example:**  
> A company's IT department prepares **one standard laptop image** with Windows, Office, antivirus and VPN installed. Every new employee gets a laptop cloned from that image. Nobody installs software one by one. An AMI does the same for servers.
 
### Why Do We Need AMIs?
 
Without an AMI, every new server needs manual work:
 
```text
 WITHOUT AMI                                    WITH AMI
 -----------                                    --------
 Launch blank EC2                               Launch EC2 from AMI
   -> install Nginx                                  |
   -> install Node.js                                v
   -> copy app code                             Server ready in 1-2 minutes
   -> configure settings                        (everything is already there)
   -> repeat for every server  😫
```
 
---
 
## 🧩 2. What is Inside an AMI?
 
```text
 +------------------------------------------+
 |                  AMI                     |
 |                                          |
 |  [ Operating System ]  Linux / Windows   |
 |  [ Application Server ] Nginx / Apache   |
 |  [ Installed Software ] Node, PHP, etc.  |
 |  [ Configuration ]     settings, users   |
 |  [ Storage Snapshots ] root + data disks |
 |  [ Launch permissions ] who can use it   |
 +------------------------------------------+
                    |
                    v
          Launch EC2 instances
          (Server 1, 2, 3 ... n)
```
 
> 🔗 **Connection with EBS:** An AMI's disks are stored as **EBS snapshots**. When you create an AMI, AWS takes snapshots of the instance's EBS volumes. When you launch from the AMI, new EBS volumes are created from those snapshots.
 
---
 
## 🏷️ 3. Types of AWS AMIs
 
| Type | Who Can Use It | Examples | Common Use Case | Real-Life Analogy |
| :--- | :--- | :--- | :--- | :--- |
| **Public AMI** | All AWS users | Ubuntu, Amazon Linux, CentOS | Testing and development environments | Free templates in Microsoft Word that anyone can use |
| **Private AMI** | Only your account (or accounts you share with) | Your own Nginx + Node.js app image | Customized production setups | Your company's own secret recipe, only for your staff |
| **Paid / Marketplace AMI** | Anyone who pays, from AWS Marketplace | LAMP stack, enterprise software, security tools, databases | Deploying pre-built solutions quickly | Buying a ready-made meal kit instead of cooking from scratch |
 
> **💡 Real-Life Examples:**
> - **Public:** A student launches an Ubuntu public AMI to practice Linux commands.
> - **Private:** A startup creates an AMI with their Node.js app + Nginx and uses it for all production servers.
> - **Marketplace:** A company buys a ready-made firewall/security appliance AMI instead of building one.
 
---
 
## 💳 4. Use Case of Paid AMIs — Example: LAMP Stack
 
**LAMP** = **L**inux + **A**pache + **M**ySQL + **P**HP. It is a popular stack for running websites (WordPress, PHP apps, etc.).
 
### Benefits
 
| Benefit | Explanation | Real-Life Example |
| :--- | :--- | :--- |
| **Rapid Deployment** | Stack is pre-configured. No need to manually install and configure Apache, MySQL and PHP. | Buying a **furnished flat** instead of buying furniture one by one |
| **Scalability and Load Balancing** | Running on AWS lets you scale quickly with traffic. An Elastic Load Balancer distributes requests. | A restaurant opening extra counters during a rush hour |
| **Cost Efficiency** | You pay only for the infrastructure and the software according to your usage. | Paying for a taxi only for the kilometres you travel |
 
```text
        Users
          |
          v
   +--------------+
   | Elastic Load |
   |  Balancer    |
   +------+-------+
          |
   +------+--------+---------+
   |               |         |
   v               v         v
 EC2 (LAMP)    EC2 (LAMP)  EC2 (LAMP)    <-- all launched from the same AMI
```
 
---
 
## 🛠️ 5. Practical 1 — Create a Custom AMI
 
### What We Will Do
 
```text
 [1] Launch EC2   -->  [2] Install software  -->  [3] Run cleanup script
                                                          |
 [6] Launch new EC2  <--  [5] Wait: Available  <--  [4] Create Image (AMI)
     from this AMI
```
 
### Step A — Launch a base EC2 instance
 
1. Go to **AWS Console → EC2 → Instances → Launch instance**.
2. Name: `ami-source-server`. Choose Amazon Linux or Ubuntu, `t2.micro`/`t3.micro`, a key pair.
3. In **Security group**, allow **SSH (22)** and **HTTP (80)**.
4. Launch the instance.
 
### Step B — Install and configure your software
 
Connect via SSH / EC2 Instance Connect, then (Amazon Linux example):
 
```bash
sudo yum update -y
sudo yum install -y nginx
sudo systemctl enable --now nginx
echo "<h1>Hello from my custom AMI</h1>" | sudo tee /usr/share/nginx/html/index.html
```
 
(On Ubuntu, use `sudo apt update && sudo apt install -y nginx` and the page is at `/var/www/html/index.html`.)
 
Open `http://<public-ip>` in the browser to check that it works ✅.
 
### Step C — Clean up before creating the image (Important!)
 
An AMI is a **complete copy** of the server. If you leave secrets on it, **every future server will carry those secrets**. So remove sensitive and temporary data first.
 
```bash
#!/bin/bash
# Remove SSH keys
rm -rf ~/.ssh/authorized_keys
 
# Clear user credentials and history
rm -rf ~/.aws/credentials
rm -rf ~/.git-credentials
rm -rf ~/.bash_history
 
# Clean system logs and temporary files
rm -rf /var/log/*
rm -rf /tmp/*
rm -rf /var/tmp/*
 
# Remove user accounts
deluser tempuser --remove-home
 
# Lock root account
passwd -l root
 
# Reset configuration files (example for Nginx)
rm -rf /etc/nginx/nginx.conf
```
 
| Part of the Script | Why We Do It | Real-Life Example |
| :--- | :--- | :--- |
| Remove SSH keys | Old keys should not give access to new servers | Changing the locks before handing over a flat |
| Remove AWS / Git credentials | Passwords or tokens must never be copied to new servers | Wiping your saved passwords from a laptop before giving it to a colleague |
| Clear bash history | History may show secret commands and passwords | Clearing browser history on a shared computer |
| Clean logs and temp files | New servers should start fresh; saves space | Emptying the dustbin before moving in |
| Remove temp user accounts | No unwanted logins on new servers | Collecting guest passes after an event |
| Lock root account | Stops direct root login | Locking the master key in a safe |
| Reset config files (example: Nginx) | Remove environment-specific settings | Clearing the whiteboard after a meeting |
 
> ⚠️ **Be careful with this script:**
> - Run it **only on the source/template server**, never on a live production server.
> - The last line (`rm -rf /etc/nginx/nginx.conf`) is only an **example** of resetting a config. If you delete the config, Nginx will not start on new servers unless you restore it (for example with a **User Data** script). Use it only when you really want a clean config.
> - After removing `authorized_keys` and logs, you may lose SSH access to this source server. That is fine for a one-time template, because new instances launched from the AMI get their key pair again at launch.
> - Run it with `sudo` (or as root) so that `/var/log` and `/etc` can be cleaned, and change `tempuser` to your actual temporary user (the command only works if that user exists).
 
### Step D — Create the image (AMI)
 
1. In the console go to **EC2 → Instances**.
2. Select `ami-source-server`.
3. Click **Actions → Image and templates → Create image**.
4. Fill in:
   - **Image name:** `my-nginx-ami-v1`
   - **Description:** `Nginx web server base image`
   - **No reboot:** leave **unchecked** (recommended). AWS will briefly **reboot** the instance so the file system is consistent. Enabling "No reboot" is faster but may give an inconsistent image.
   - **Instance volumes:** check size, type and *Delete on termination* of the volumes.
5. Click **Create image**.
 
### Step E — Wait until the AMI is available
 
1. Go to **EC2 → Images → AMIs**.
2. Check **Status**: `pending` → `available`. (This can take a few minutes; snapshots are created in the background.)
3. You can also see the snapshots under **EC2 → Elastic Block Store → Snapshots**.
 
### Step F — Launch a new instance from the AMI
 
1. **EC2 → Images → AMIs →** select `my-nginx-ami-v1` → **Launch instance from AMI**.
2. Choose instance type, key pair and security group (allow HTTP 80).
3. Launch it, then open `http://<new-public-ip>`.
4. You should see **"Hello from my custom AMI"** without installing anything ✅.
 
### What Gets Captured? (Summary)
 
All of these are included in the AMI:
 
- ✅ Installed applications
- ✅ Configuration settings
- ✅ Environment variables
- ✅ Network configurations (inside the OS)
- ✅ DNS settings (inside the OS)
- ✅ Users
- ✅ Firewall settings (OS-level firewall such as `iptables`/`ufw`)
 
An AMI is essentially a **complete snapshot** of the instance **at the point in time** you created the image. A new EC2 launched from it boots up like an **exact clone** of the original, with all installed software and settings intact.
 
> ⚠️ **Exam / Interview Tip:** The firewall that is captured is the **one inside the operating system**. **Security Groups** are a separate AWS network feature (attached to the instance, not stored in the AMI). You must select a security group again when you launch a new instance. The same goes for the key pair, IAM role, and the public IP address, which are chosen at launch time.
 
> ⚠️ **Data note:** Because an AMI copies the **disks**, files saved on the volumes (including your data) are also included. That is why cleaning secrets is important.
 
---
 
## 🌍 6. Practical 2 — Copy / Share an AMI
 
An AMI is **Region specific**. If you want to use it in another region (e.g., Mumbai → Singapore), you must **copy** it.
 
```text
   Mumbai (ap-south-1)                          Singapore (ap-southeast-1)
  +---------------------+      copy AMI       +---------------------+
  |  my-nginx-ami-v1    | ------------------> |  my-nginx-ami-v1    |
  +---------------------+                     +---------------------+
```
 
### Copy to another Region
 
1. **EC2 → Images → AMIs →** select the AMI.
2. **Actions → Copy AMI**.
3. Select **Destination Region** (e.g., Singapore), a name, and (optional) encryption.
4. Click **Copy AMI**.
5. Switch the Console region to Singapore. Wait for the status to become `available`.
 
### Share with another AWS account (Private AMI)
 
1. Select the AMI → **Actions → Edit AMI permissions**.
2. Choose **Private** and add the **AWS account ID** you want to share with → **Save changes**.
3. If the AMI is encrypted, also share the KMS key.
 
> **💡 Real-Life Example:**  
> A company's DevOps team builds a secure, approved server image and shares it with the QA team's AWS account, so everyone uses the same approved base.
 
### Delete an AMI (Clean up)
 
AMI cleanup is **two steps**:
 
1. **Deregister the AMI:** **Actions → Deregister AMI**.
2. **Delete its snapshots:** go to **Snapshots** and delete the related snapshots (otherwise you keep paying for them).
 
---
 
## ⚖️ 7. Launch Template vs Create Image (AMI)
 
These two sound similar but do different jobs.
 
| Feature | Create Launch Template | Create Image (AMI) |
| :--- | :--- | :--- |
| **Purpose** | Create a reusable **blueprint** for launching instances | Create a custom AMI **snapshot** of an instance |
| **Content** | Contains **configuration settings** (e.g., AMI, instance type, security groups, etc.) | Captures **OS, applications, configurations, and data** |
| **Reusability** | Used repeatedly to launch new instances in a consistent way | Used to create new instances that replicate the captured image |
| **Use Cases** | Auto Scaling, Spot Instances, standardizing instance settings | Backup, replication, migrating instances to another region |
| **Versioning** | Can have **multiple versions** for different configurations | Typically, an AMI is a **point-in-time** capture of an instance |
 
> **💡 Real-Life Example:**  
> - **AMI** = the **food itself** (a fully cooked, ready meal).  
> - **Launch Template** = the **order form** (which meal, which size, which plate, delivery address). The order form *points to* the meal, but it does not contain the meal.
 
> A launch template usually **uses an AMI inside it**. They work together: AMI = *what software to run*, Launch Template = *how to launch it*.
 
```text
   +-----------------------------+
   |       Launch Template       |
   |  - AMI ID  -----------------+---> [ AMI: OS + software + config ]
   |  - Instance type (t3.micro) |
   |  - Key pair                 |
   |  - Security group           |
   |  - Storage, User data, Tags |
   +--------------+--------------+
                  |
                  v
        Auto Scaling / Launch instances
```
 
---
 
## 🧪 8. Practical 3 — Create a Launch Template
 
### Goal
 
Create a reusable blueprint so you (or Auto Scaling) can launch the same server every time with **one click**.
 
### Steps
 
1. Go to **EC2 → Instances → Launch Templates → Create launch template**.
2. **Template name:** `nginx-web-template` and a version description (e.g., `v1 first version`).
3. **Application and OS Images:** choose **My AMIs** → select `my-nginx-ami-v1`.
4. **Instance type:** `t3.micro`.
5. **Key pair:** select your key pair.
6. **Network settings / Security groups:** select a security group that allows HTTP (80) and SSH (22).
7. **Storage:** keep the defaults or adjust.
8. (Optional) **Advanced details:** add **IAM instance profile** and **User data** script.
9. Click **Create launch template**.
 
### Launch an instance from the template
 
1. **EC2 → Launch Templates →** select `nginx-web-template`.
2. **Actions → Launch instance from template**.
3. Choose the **version** to use, then **Launch instance**.
 
### Create a new version (Versioning in action)
 
1. Select the template → **Actions → Modify template (Create new version)**.
2. Change a setting (e.g., instance type `t3.small`, or a newer AMI `my-nginx-ami-v2`).
3. **Create template version**.
4. Optionally **Set default version** so everyone gets the new one.
 
> **💡 Real-Life Example (Auto Scaling):**  
> An online store expects heavy traffic on a sale day. Auto Scaling needs to start new servers by itself. It reads the **launch template**: "use this AMI, this instance type, this security group". Within minutes, extra identical servers are running.
 
---
 
## 🤖 9. EC2 Image Builder
 
### The Problem
 
Creating AMIs manually (launch, install, clean up, create image, test) is **slow and error-prone**, especially if you need new AMIs every week for security patches.
 
### The Solution: EC2 Image Builder
 
**EC2 Image Builder** is an AWS service that **automates the creation, testing and distribution of AMIs**. It can run at regular intervals (daily, weekly or monthly).
 
- 💲 **Free:** There is no charge for the Image Builder service itself. You pay only for the underlying AWS resources it uses (like the temporary EC2 instance, snapshots and storage).
 
> **💡 Real-Life Example:**  
> Manual AMI creation is like **hand-making each car**. Image Builder is a **car assembly line** (robot arms): it takes a base chassis, adds the parts, tests every car, and ships it to showrooms (regions) automatically.
 
### How It Works
 
```text
 +------------+     +------------------+     +--------------------+
 | Base image | --> | EC2 Image Builder| --> | Customize software |
 | (e.g. Amazon|     | (start with a    |     | installed on image |
 |  Linux)    |     |  base image)     |     +---------+----------+
 +------------+     +------------------+               |
                                                       v
 +--------------------+     +-------------------+   +---------------------+
 | Distribute "golden"| <-- | Test image with   | <-- | Secure image with   |
 | image to selected  |     | AWS-provided tests|     | AWS-provided and/or |
 | AWS Regions        |     | and/or your own   |     | custom templates    |
 +--------------------+     +-------------------+   +---------------------+
```
 
| Stage | What Happens | Real-Life Analogy |
| :--- | :--- | :--- |
| **1. Base image** | Start with a basic image (e.g., Amazon Linux) | Raw chassis of a car |
| **2. Customize** | Install your software and tools | Adding engine, seats, music system |
| **3. Secure** | Apply security hardening templates | Fitting airbags and locks |
| **4. Test** | Run AWS-provided and/or your own tests | Crash-testing and quality check |
| **5. Distribute** | Send the "golden image" to chosen regions | Shipping cars to showrooms in different cities |
 
> 🌟 **Golden Image:** A fully tested, approved, secure AMI that the whole company uses as the standard.
 
### Benefits
 
- Automates creation, testing and deployment of AMIs
- Can be scheduled (daily / weekly / monthly) to include the latest OS patches
- Consistent and secure images, with less manual work
 
---
 
## 🧪 10. Practical 4 — Create an Image Pipeline with EC2 Image Builder
 
### Steps (Console)
 
1. Go to **AWS Console → search "EC2 Image Builder"**.
2. Click **Create image pipeline**.
 
**Step 1 — Pipeline details**
 
- Name: `nginx-golden-image-pipeline`
- Build schedule: **Manual** (for practice) or **Scheduled** (e.g., weekly).
 
**Step 2 — Choose recipe**
 
- **Create new recipe**
- **Image type:** Amazon Machine Image (AMI)
- **Recipe name / version:** `nginx-recipe` / `1.0.0`
- **Base image:** Select managed image, e.g., *Amazon Linux 2023*.
- **Build components:** add AWS-provided ones, e.g., `update-linux` and `amazon-cloudwatch-agent-linux` (or create your own component that installs Nginx).
- **Test components:** add a test such as `simple-boot-test-linux` (checks that the image boots).
 
**Step 3 — Define infrastructure configuration**
 
- Create/choose an **IAM role** for Image Builder (it needs `EC2InstanceProfileForImageBuilder` and `AmazonSSMManagedInstanceCore` policies).
- Choose the instance type (e.g., `t3.micro`), VPC/subnet and security group.
 
**Step 4 — Define distribution settings**
 
- Select the **output AMI name** (e.g., `nginx-golden-{{ imagebuilder:buildDate }}`).
- Select the **Regions** where the AMI should be distributed (e.g., Mumbai, Singapore).
 
**Step 5 — Review and create the pipeline**
 
3. Click **Create pipeline**.
4. Select the pipeline → **Actions → Run pipeline**.
5. Wait for the image status to become **Available**. You will find the new AMI under **EC2 → AMIs**.
 
```text
   Pipeline run
       |
       v
  Launch temp EC2 -> Install/patch -> Test -> Create AMI -> Terminate temp EC2 -> Share to Regions
```
 
> **💡 Real-Life Example:**  
> A bank must patch its servers monthly. Image Builder automatically builds a **new patched AMI on the 1st of every month**, tests it, and distributes it to all regions. Teams only need to switch to the latest AMI.
 
---
 
## 📝 11. AMI Key Facts to Remember
 
| Point | Explanation |
| :--- | :--- |
| **Region specific** | An AMI exists in one region. Copy it to use elsewhere. |
| **Backed by EBS snapshots** | Disk data of an AMI is stored as snapshots. |
| **Not instantly updated** | An AMI is a point-in-time copy. If you change the server later, create a **new AMI version**. |
| **Immutable** | You cannot edit an existing AMI. Build a new one (`v1`, `v2`, ...). |
| **Cost** | AMI itself is free. You pay for the **snapshot storage** behind it (plus license fees for paid AMIs). |
| **Deleting** | Deregister the AMI **and** delete its snapshots. |
| **Naming tip** | Add version/date in names, e.g., `web-app-v2-2026-12-22`. |
 
---
 
## 🆚 12. AMI vs EBS Snapshot (Common Confusion)
 
| Feature | EBS Snapshot | AMI |
| :--- | :--- | :--- |
| **What it backs up** | One EBS volume | The whole instance setup (OS + software + config + volumes) |
| **Can launch a server directly?** | ❌ No (you create a volume first) | ✅ Yes |
| **Best for** | Backing up/copying a **disk** | **Cloning/replicating a server** |
| **Analogy** | Photo of one hard drive | Photo of the whole computer, ready to be recreated |
 
---
 
## ✅ 13. Quick Revision Summary
 
| # | Point |
| :---: | :--- |
| 1 | AMI = template (OS + software + config) used to launch EC2 instances consistently. |
| 2 | Three types: **Public** (free, for all), **Private** (your account), **Marketplace/Paid** (third-party, ready-made). |
| 3 | Public → testing/dev. Private → custom production. Marketplace → pre-built enterprise solutions. |
| 4 | Benefits of Marketplace AMIs (e.g., LAMP): rapid deployment, scalability with load balancer, pay-as-you-use. |
| 5 | **Run a cleanup script before creating an AMI**: remove SSH keys, credentials, history, logs, temp files, temp users; lock root. |
| 6 | Create AMI: **EC2 → Select instance → Actions → Image and templates → Create image**. |
| 7 | AMI captures applications, configs, environment variables, network/DNS settings, users, OS firewall; it is a **complete snapshot at a point in time**. |
| 8 | A new instance from an AMI boots as an **exact clone** of the original. |
| 9 | **Launch Template** = reusable blueprint (settings, versioned). **AMI** = point-in-time image of an instance. |
| 10 | Launch templates → Auto Scaling, Spot, standardizing. AMI → backup, replication, migration to another region. |
| 11 | **EC2 Image Builder** automates build → customize → secure → test → distribute "golden" AMIs; can run on a schedule; the service is free. |
 
---
 
## 🎯 14. Common Interview Questions
 
1. **What is an AMI?** A template with the OS, software and configuration used to launch EC2 instances.
2. **Why do we create custom AMIs?** To launch many identical servers quickly and for backup/replication.
3. **Are AMIs region specific?** Yes. Copy the AMI to use it in another region.
4. **Difference between a Launch Template and an AMI?** An AMI is the image of the server (what to run). A launch template is the blueprint of how to launch (type, security group, key pair, AMI, etc.) and supports versions.
5. **How do you keep AMIs secure?** Clean secrets/keys/history before creating, use encryption, share only with specific accounts, and use Image Builder with security hardening.
6. **How do you automate AMI creation?** With EC2 Image Builder (scheduled pipelines), or AWS Backup/DLM policies.
7. **How do you delete an AMI fully?** Deregister it and delete its associated snapshots.
8. **Does an AMI include security groups?** No. Security groups, key pair, IAM role and IP are chosen when launching.
9. **What is a golden AMI?** A hardened, tested, approved AMI that the organization uses as its standard base.
 
