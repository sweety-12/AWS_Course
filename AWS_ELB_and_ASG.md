# AWS ELB & ASG — Revision Notes
 
---
 
## 🧠 1. First, Understand the Terms
 
Before ELB and ASG, we need to be clear about four words that are often mixed up: **Scalability**, **Elasticity**, **High Availability** and **Load Balancing**.
 
| Term | Simple Meaning | Real-Life Example |
| :--- | :--- | :--- |
| **Scalability** | Ability to **grow** resources when traffic or users increase | A tea stall that gets more customers buys a bigger stove or opens a second stall |
| **Elasticity** | Ability to **automatically add AND remove** resources as demand changes | A wedding caterer who calls extra cooks only for the dinner rush, then sends them home |
| **High Availability (HA)** | Keep the service **up and running with minimal downtime** | A hospital with a backup generator, so lights never go off |
| **Load Balancing** | **Spreading** incoming requests across many servers | A traffic police officer directing cars to different lanes |
 
---
 
## 📈 2. Scalability
 
> Scalability = the ability to grow your system's resources when your application or website gets more traffic or more users.
 
```text
   Many users  --->  [ Single Server ]  😵  Overloaded, slow, crashes!
```
 
There are **two ways** to scale:
 
### 2.1 Vertical Scalability (Scaling Up)
 
Add **more power (CPU, RAM)** to your **existing** server.
 
- Example: change the instance from `t2.micro` to `m5.large`.
 
```text
   t2.micro (1 vCPU, 1 GB)   ---->   m5.large (2 vCPU, 8 GB)
        [ small ]                         [ BIG ]
```
 
> **💡 Real-Life Example:**  
> Your laptop is slow, so you upgrade it with more RAM and a faster processor. It is still **one** laptop, just stronger.
 
**Limits:**
- There is a **maximum size** of a single server.
- You usually need to **stop/restart** the instance to change its type (downtime).
- If that one server fails, everything fails.
 
### 2.2 Horizontal Scalability (Scaling Out)
 
Add **more instances (servers)** to share the load. You can put more EC2 instances **behind a load balancer**.
 
```text
   Before:   [ Server 1 ]
 
   After:    [ Server 1 ]  [ Server 2 ]  [ Server 3 ]   <-- add more as needed
```
 
> **💡 Real-Life Example:**  
> A bank branch gets very crowded. Instead of making one clerk work faster, the bank **opens more counters** with more clerks.
 
### Vertical vs Horizontal
 
| Feature | Vertical (Scale Up) | Horizontal (Scale Out) |
| :--- | :--- | :--- |
| **What changes** | Size of one server | Number of servers |
| **Example** | `t2.micro` → `m5.large` | 1 EC2 → 5 EC2 |
| **Downtime** | Usually needed | Not needed |
| **Upper limit** | Yes (hardware limit) | Almost unlimited |
| **Failure impact** | Single point of failure | If one fails, others still work |
| **AWS tools** | Change instance type | **ELB + ASG** |
| **Analogy** | A stronger worker | More workers |
 
---
 
## 🛡️ 3. High Availability (HA)
 
> HA = keeping your service **up and running with minimal downtime**, so it is always accessible to users.
 
**Example:** Run resources in **multiple Availability Zones (AZs)**.
 
```text
               Mumbai Region
   +-----------+   +-----------+   +-----------+
   |   AZ a    |   |   AZ b    |   |   AZ c    |
   | [Server]  |   | [Server]  |   | [Server]  |
   +-----------+   +-----------+   +-----------+
 
   If AZ a has a power cut or fire, AZ b and c keep serving users ✅
```
 
> **💡 Real-Life Example:**  
> A big company has offices in three cities. If one city has a flood, the other two offices continue working. Customers never notice.
 
---
 
## 🔄 4. Elasticity
 
> Elasticity = the ability to **automatically adjust resources** as demand changes, adding more when needed and **removing** when no longer necessary.
 
**Example:** ASG (Auto Scaling Group).
 
```text
   Demand:     LOW      -->     HIGH     -->    LOW
   Servers:   [ 2 ]     -->   [ 6 ]      -->  [ 2 ]
                          (scale out)       (scale in, save money)
```
 
> **💡 Real-Life Example:**  
> An electricity-saving AC that cools more when the room is full of people and reduces power when the room is empty. You get comfort **and** save the bill.
 
### Scalability vs Elasticity (Common Confusion)
 
| | Scalability | Elasticity |
| :--- | :--- | :--- |
| **Meaning** | Can the system **grow** to handle more load? | Can the system **grow AND shrink automatically**? |
| **Automatic?** | Not necessarily (can be manual) | ✅ Yes |
| **Focus** | Handling long-term growth | Matching short-term ups and downs, and saving cost |
 
---
 
## ⚖️ 5. What is Load Balancing?
 
A **Load Balancer** sits in front of your servers. Users talk to the load balancer, and it forwards each request to one of the healthy servers.
 
```text
   Users                  Load Balancer                 Servers
                                                      +----------+
  [User 1] ------\                              /---> | Server a |
  [User 2] -------->   [ LOAD  BALANCER ]  ----+----> | Server b |
  [User 3] ------/                              \---> | Server c |
                                                      +----------+
```
 
With servers spread across AZs in Mumbai:
 
```text
                                         Mumbai
                                 +--> [ Server in AZ a ]
  Users --> [ Load Balancer ] ---+--> [ Server in AZ b ]
                                 +--> [ Server in AZ c ]
```
 
> **💡 Real-Life Example:**  
> At a big **railway station or mall**, a **queue manager** at the entrance sends visitors to the counter with the shortest line. Nobody has to choose, and no counter is overloaded.
 
---
 
## 🧰 6. Elastic Load Balancer (ELB) — Key Points
 
**ELB (Elastic Load Balancing)** is AWS's managed load balancing service. AWS handles the setup, scaling and maintenance of the load balancer itself.
 
| Feature | What It Means | Real-Life Example |
| :--- | :--- | :--- |
| **Distributes traffic** | Splits incoming traffic across multiple servers so no single server gets overloaded | A teacher distributing homework evenly among all assistants |
| **Improves availability** | If one server goes down, traffic is automatically sent to the working servers | If one billing counter closes, the queue manager sends people to the others |
| **Scales resources** | Helps manage high demand by distributing load across more servers added at peak times | More counters opened during festival shopping |
| **Single point of access** | Only the load balancer's **DNS name** needs to be exposed to users. Servers can stay hidden | One reception desk for the whole company. Visitors never see the internal rooms |
| **HA across AZs** | The load balancer can spread traffic across servers in multiple AZs | Branches in several cities served by one customer care number |
 
### Health Checks (Very Important)
 
The load balancer **regularly pings** each server (for example, `GET /` on port 80). If a server fails the check, the load balancer **stops sending traffic** to it until it recovers.
 
```text
   LB --ping--> Server a   ✅ healthy   --> gets traffic
   LB --ping--> Server b   ❌ unhealthy  --> NO traffic
   LB --ping--> Server c   ✅ healthy   --> gets traffic
```
 
> **💡 Real-Life Example:**  
> A restaurant manager sends customers only to waiters who are present. If a waiter is on break or sick, the manager skips that table.
 
---
 
## 🏷️ 7. Types of Load Balancers
 
| Type | Layer | Protocols | Best For | Real-Life Example |
| :--- | :---: | :--- | :--- | :--- |
| **ALB** (Application Load Balancer) | **Layer 7** (Application) | HTTP, HTTPS | Web applications, websites, APIs, microservices | A smart receptionist who **reads your request** ("I want the billing department") and sends you to the right desk |
| **NLB** (Network Load Balancer) | **Layer 4** (Transport) | TCP, UDP, TLS | **High performance, low latency**: gaming, financial apps | A super-fast courier who doesn't open the parcel, just delivers it quickly |
| **GWLB** (Gateway Load Balancer) | Layer 3 (Network) | IP packets | Deploy, scale and manage **third-party virtual appliances** such as firewalls and monitoring tools | A security checkpoint that every vehicle must pass through before entering a campus |
 
### 7.1 ALB — Application Load Balancer
 
- Understands **HTTP/HTTPS** requests (it can read URLs, headers, hostnames).
- Supports **smart routing**, e.g. path-based and host-based:
 
```text
   /shop/*     --->  Shopping servers
   /pay/*      --->  Payment servers
   /images/*   --->  Image servers
   api.site.com --->  API servers
```
 
- Can send traffic to EC2 instances, containers, IP addresses and **Lambda functions**.
- Supports HTTPS (SSL/TLS certificate) termination.
 
> **💡 Real-Life Example:** An e-commerce site like Flipkart/Amazon sends `/cart` traffic to cart servers and `/search` traffic to search servers using one ALB.
 
### 7.2 NLB — Network Load Balancer
 
- Works at **TCP/UDP level** and handles **millions of requests per second** with very low latency.
- Gives a **static IP address** per AZ (can use Elastic IPs).
- Doesn't understand URLs. It only sees IP addresses and ports.
 
> **💡 Real-Life Example:** An online multiplayer game (like BGMI/Free Fire servers) or a stock trading app, where even a small delay is a problem.
 
### 7.3 GWLB — Gateway Load Balancer
 
- Used when all your traffic must first go through **security/inspection appliances** (firewalls, intrusion detection, deep packet inspection) from third-party vendors.
- Traffic flow: `Users → GWLB → Appliance (firewall) → back to GWLB → Application`.
 
> **💡 Real-Life Example:** At an airport, every passenger passes through the same security scanners before reaching the gates. GWLB makes all traffic pass through the firewalls before reaching your app.
 
*(Note: there is also an older **Classic Load Balancer** (CLB). It is a legacy type, and AWS recommends ALB/NLB for new projects.)*
 
### Quick Decision Guide
 
```text
 Website / REST API / HTTP-HTTPS? ---------------> ALB
 Gaming / Very fast TCP/UDP / Static IP? --------> NLB
 Need to plug in a third-party firewall? --------> GWLB
```
 
---
 
## 🧪 8. Practical 1 — Create an Application Load Balancer (ALB)
 
### What We Will Do
 
```text
 [1] Launch 2+ EC2 (web server)  -->  [2] Security Groups (HTTP + SSH)
                                                    |
 [5] Test with ALB DNS name  <--  [4] Target group + health check
                                                    |
                               [3] Create internet-facing ALB
```
 
### Step A — Set up EC2 instances (at least 2)
 
1. Go to **EC2 → Instances → Launch instances**.
2. Name: `web-server`. Number of instances: **2** (or launch twice).
3. AMI: **Amazon Linux**. Type: `t2.micro`/`t3.micro`. Select a key pair.
4. **Network settings:** To use multiple AZs, launch the instances in **different subnets/AZs** (e.g., `ap-south-1a` and `ap-south-1b`).
5. **Security group:** Create `web-sg` that allows **SSH (22)** and **HTTP (80)**. (We will tighten it later.)
6. Expand **Advanced details → User data**, and paste this script:
 
```bash
#!/bin/bash
sudo yum update -y
# Install Apache web server (httpd)
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
# Create a simple HTML file to verify the web server is running, including dynamic hostname
echo "<html><h1>Welcome to Apache Web Server on Amazon Linux - $(hostname)!</h1></html>" > /var/www/html/index.html
```
 
> **What does this script do?**  
> It installs Apache, starts it, and creates a web page that **shows the server's hostname**. Later, when we refresh the load balancer URL, the hostname changes. This **proves** that traffic is being shared between servers.
 
7. Add **tags** for easy identification, e.g. `Name = web-server-1` and `web-server-2`.
8. **Launch** and wait for both instances to be **Running** and **2/2 checks passed**.
9. Test each one: open `http://<public-ip>` for each instance, and you should see the welcome page ✅.
 
### Step B — Create the Target Group (Register Targets)
 
A **Target Group** is the list of servers where the load balancer sends traffic.
 
1. Go to **EC2 → Load Balancing → Target Groups → Create target group**.
2. **Target type:** `Instances`.
3. **Name:** `web-tg`. **Protocol:** HTTP, **Port:** 80, **VPC:** your VPC.
4. **Health checks:** Protocol HTTP, **Path:** `/`.  
   (Under *Advanced health check settings* you can set interval, healthy threshold, etc.)
5. Click **Next**. Select both EC2 instances → click **Include as pending below** (port 80).
6. Click **Create target group**.
 
### Step C — Configure Security Groups
 
Create a **separate security group for the load balancer**:
 
1. **EC2 → Security Groups → Create security group.**
2. Name: `alb-sg`. Inbound rule: **HTTP (80)** from `0.0.0.0/0` (anywhere).
3. Create it.
 
*(Best practice: edit `web-sg` so **HTTP (80)** is allowed **only from `alb-sg`**. Then users cannot bypass the load balancer. Keep SSH (22) for your own IP.)*
 
```text
   Internet --80--> [ALB: alb-sg] --80--> [EC2: web-sg (allows 80 only from alb-sg)]
```
 
### Step D — Create the Application Load Balancer
 
1. **EC2 → Load Balancing → Load Balancers → Create load balancer**.
2. Choose **Application Load Balancer → Create**.
3. **Name:** `my-alb`.
4. **Scheme:** **Internet-facing** (so users on the internet can reach it).
5. **IP address type:** IPv4.
6. **Network mapping:** Choose your VPC and select **at least two AZs** (the same AZs where your instances are running).
7. **Security groups:** Remove the default and select `alb-sg`.
8. **Listeners and routing:** Protocol **HTTP**, Port **80** → **Forward to** `web-tg`.
9. Click **Create load balancer**.
 
### Step E — Test the Load Balancer
 
1. Wait until the ALB state is **Active** (1–3 minutes).
2. Go to **Target Groups → web-tg → Targets** tab. Wait until both targets show **Healthy**.
3. Copy the **DNS name** of the ALB, e.g. `my-alb-123456789.ap-south-1.elb.amazonaws.com`.
4. Paste it into the browser. You will see: `Welcome to Apache Web Server ... - ip-172-31-xx-xx`.
5. **Refresh the page several times.** The hostname **changes** between your servers. This shows **traffic distribution** ✅.
 
### Step F — Test High Availability
 
1. Go to EC2 and **stop** one instance (e.g., `web-server-1`).
2. Wait for the health check to fail (see the target become **Unhealthy** in the target group).
3. Refresh the ALB URL. You now only see the other server's hostname, and the site **stays available** ✅.
4. Start the stopped instance. It becomes healthy again and receives traffic.
 
### What We Learned (Key Concepts)
 
- **Traffic distribution:** Requests are shared among servers.
- **High availability:** One server fails, the site still works.
- **Scalability:** To handle more traffic, just register more servers in the target group.
 
### Clean up (to avoid charges)
 
Delete in this order: **Load balancer → Target group → EC2 instances → extra security groups.** (An ALB costs money every hour it exists.)
 
---
 
## 🤖 9. Auto Scaling Group (ASG)
 
> **ASG** is a service that **automatically adds or removes EC2 instances** based on demand, so your application is always available. It scales **up/out** when more capacity is needed and scales **down/in** during low usage to save costs, keeping the right number of servers running at all times.
 
> **💡 Real-Life Example:**  
> A **cab company** keeps 10 cabs ready at night, but during rush hours or rain (high demand), it automatically puts 30 cabs on the road. After the rush, extra cabs go back to the garage. Customers always get a ride, and the company doesn't pay for idle cabs.
 
### ELB and ASG Together
 
- **ELB** = distributes traffic to servers.
- **ASG** = decides **how many** servers exist.
 
```text
                        +----> [ EC2 (AZ a) ]
 Users --> [ ELB ] -----+----> [ EC2 (AZ b) ]   <-- all managed by the ASG
                        +----> [ EC2 (AZ c) ]       (adds/removes servers automatically)
```
 
---
 
## ⚙️ 10. Functions of ASG
 
| Function | What It Does | Real-Life Example |
| :--- | :--- | :--- |
| **Automatic scaling** | Increase or decrease the number of EC2 instances based on demand | Opening/closing billing counters depending on the crowd |
| **Maintain instance health** | Automatically **replaces unhealthy instances** | If a delivery bike breaks down, the company immediately sends a new one |
| **Use scaling policies** | Rules based on metrics like **CPU usage** or **request count** | "If kitchen is busy above 70%, call more cooks" |
| **Ensure availability** | Always keeps a **defined number** of instances running | A hospital must always have at least 2 doctors on duty |
| **Schedule scaling** | Pre-configure scaling at **specific times** (e.g., traffic peaks) | Adding extra staff before a known sale at 12 AM |
| **Distribute instances** | Deploys instances across **multiple AZs** for HA | Staff placed in different office buildings |
| **Integrate with ELB** | Attaches instances to a load balancer to automatically balance traffic | New cabs automatically get added to the dispatch app |
| **Optimize costs** | Scales down in low demand to save infrastructure costs | Switching off unused AC and lights |
 
---
 
## 📏 11. ASG Capacity: Minimum, Desired and Maximum
 
```text
   Minimum size     = 2   (never go below this)
   Desired capacity = 2   (how many should be running right now)
   Maximum size     = 4   (never go above this)
 
   +--------------------------------------------------------+
   |                 Auto Scaling Group                     |
   |                                                        |
   |   [Server1] [Server2]    [ ----- ]   [ ----- ]         |
   |    running   running     (dotted = scale out as needed)|
   |   |-- Min --|                                          |
   |   |---- Desired ----|                                  |
   |   |------------------ Maximum ---------------------|   |
   +--------------------------------------------------------+
```
 
| Setting | Meaning | Real-Life Example |
| :--- | :--- | :--- |
| **Minimum size** | The least number of instances always running | A shop that always keeps at least 2 staff, even at midnight |
| **Desired capacity** | The number of instances the ASG tries to keep running right now | Today's planned staff count |
| **Maximum size** | The highest number of instances it can ever launch (cost safety) | Budget limit: never hire more than 4 temporary workers |
 
> **Rule:** `Minimum ≤ Desired ≤ Maximum`.
 
---
 
## 📊 12. Scaling Policies
 
How does the ASG decide when to add or remove instances?
 
| Policy | How It Works | Real-Life Example |
| :--- | :--- | :--- |
| **Target tracking** (easiest, recommended) | You set a target, e.g. "keep average CPU at **50%**". ASG adds or removes instances to stay near it | A **thermostat**: set the room to 24°C and the AC adjusts itself |
| **Step scaling** | Different actions for different alarm sizes (e.g., CPU > 60% add 1, CPU > 80% add 3) | Small crowd = 1 extra counter. Huge crowd = 3 extra counters |
| **Simple scaling** | One alarm → one action, then waits (cooldown) | A fire alarm → one fixed response |
| **Scheduled scaling** | Scale at a **specific time/date** | Adding servers at 11:30 PM before a midnight sale |
| **Predictive scaling** | Uses past data (machine learning) to scale **before** the traffic comes | Weather forecast: carry an umbrella before it rains |
 
**Common metrics:** Average CPU utilization, network in/out, **ALB request count per target**.
 
### Scale Out vs Scale In
 
```text
   CPU high  -->  SCALE OUT (add instances)    [2] -> [3] -> [4]
   CPU low   -->  SCALE IN  (remove instances) [4] -> [3] -> [2]
```
 
### Health Checks in ASG
 
- **EC2 health check** (default): replaces an instance if the EC2 itself is impaired/stopped.
- **ELB health check** (enable it when using a load balancer): also replaces instances that the load balancer finds **unhealthy** (e.g., the web app stopped responding even though the EC2 is "running").
 
### Cooldown / Warm-up
 
After a scaling action, the ASG waits a little (cooldown / instance warm-up) so new servers can start and the metrics settle. This stops it from adding/removing instances too fast.
 
---
 
## 🧪 13. Practical 2 — Create an Auto Scaling Group
 
### What We Will Do (Order of Steps)
 
```text
 [1] Launch Template  -->  [2] Create ASG  -->  [3] Select VPC + Subnets (multi-AZ)
                                                          |
 [7] Review & Create  <-- [6] Notifications <-- [5] Scaling Policies + Health Checks
                                                          ^
                                          [4] Attach Load Balancer (optional)
```
 
### Step 1 — Create a Launch Template (or Launch Configuration)
 
The ASG needs a blueprint to know **what kind of instance to launch**.
 
1. Go to **EC2 → Launch Templates → Create launch template**.
2. **Name:** `web-asg-template`.
3. **AMI:** Amazon Linux (or your custom AMI from the AMI notes).
4. **Instance type:** `t2.micro`/`t3.micro`.
5. **Key pair:** choose yours.
6. **Security group:** select `web-sg` (HTTP + SSH).
7. **Advanced details → User data:** paste the same Apache script from Practical 1.
8. Click **Create launch template**.
 
> **Note:** *Launch Configuration* is the **older** way. AWS now recommends **Launch Templates** (they support versions and newer features).
 
### Step 2 — Create the Auto Scaling Group
 
1. Go to **EC2 → Auto Scaling → Auto Scaling Groups → Create Auto Scaling group**.
2. **Name:** `web-asg`.
3. **Launch template:** select `web-asg-template` (and a version, e.g. *Default* or *Latest*).
4. Click **Next**.
 
### Step 3 — Select VPC and Subnets
 
1. Choose your **VPC**.
2. Select **at least 2 subnets** in **different AZs** (e.g., `ap-south-1a` and `ap-south-1b`). This gives **high availability**.
3. Click **Next**.
 
### Step 4 — Attach a Load Balancer (Optional but Recommended)
 
1. Choose **Attach to an existing load balancer**.
2. Select **Choose from your load balancer target groups** → choose `web-tg` (from Practical 1).  
   *(Or select "Attach to a new load balancer" and let it create an ALB for you.)*
3. **Health checks:** tick **Turn on Elastic Load Balancing health checks** ✅.
4. Click **Next**.
 
> If you attach the ASG to the target group, remove the manually registered instances from `web-tg`. The ASG will register its own instances.
 
### Step 5 — Configure Group Size and Scaling Policies
 
1. **Group size:**
   - Desired capacity: `2`
   - Minimum capacity: `1` (or `2`)
   - Maximum capacity: `4`
2. **Scaling policies:** Select **Target tracking scaling policy**.
   - Metric type: **Average CPU utilization**
   - Target value: `50`
   - Instance warm-up: `300` seconds (default)
3. *(Optional)* **Instance maintenance policy** / **scale-in protection**: keep defaults.
 
### Step 6 — Health Checks and Notifications (Optional)
 
1. Keep the **health check grace period** (default 300 seconds), the time to let a new instance boot before checking it.
2. **Add notifications (optional):** Create an **SNS topic** and subscribe your email. You get an email whenever instances launch/terminate.
3. **Add tags:** e.g., `Name = web-asg-instance` (check "Tag new instances").
 
### Step 7 — Review and Create
 
1. Review all the settings.
2. Click **Create Auto Scaling group**.
3. Within a minute or two, the ASG launches **2 instances** automatically (see **Activity** tab and **Instance management** tab).
4. Check the target group: both new instances should become **Healthy**.
5. Open the **ALB DNS name** in the browser to see your site ✅.
 
### Step 8 — Test Self-Healing (Maintain Instance Health)
 
1. Go to **EC2 → Instances** and **terminate** one of the ASG instances manually.
2. Go back to the ASG → **Activity** tab.
3. You will see the ASG **launch a replacement** so the count returns to the desired capacity ✅.
 
> **💡 Real-Life Example:** A security guard leaves the post, and the agency automatically sends another one to keep the required number of guards.
 
### Step 9 — Test Scale Out (Load Test)
 
1. Connect to one of the ASG instances (EC2 Instance Connect).
2. Generate CPU load:
 
```bash
# start CPU-heavy background processes (one per CPU core)
for i in $(seq 1 $(nproc)); do yes > /dev/null & done
```
 
3. Wait a few minutes. Open **ASG → Monitoring** or **CloudWatch**: average CPU goes above 50%.
4. The ASG **launches new instances** (scale out), up to the maximum (4). See the **Activity** tab.
5. Stop the load:
 
```bash
pkill yes
```
 
6. After CPU drops (and the cool-down), the ASG **terminates extra instances** (scale in) back to the minimum/desired value ✅.
 
### Step 10 (Bonus) — Scheduled Scaling
 
1. Open the ASG → **Automatic scaling** tab → **Create scheduled action**.
2. Name: `sale-night`. Set **Desired = 4, Min = 2, Max = 6**.
3. Set **Recurrence** (e.g., once, or a cron schedule) and **Start time** (e.g., 11:30 PM).
4. Create another action after the sale to bring capacity back to normal.
 
### Clean Up (Important!)
 
1. **Delete the Auto Scaling group** (this also terminates its instances). If you only terminate instances by hand, the ASG will keep launching new ones!
2. Delete the **load balancer** and **target group**.
3. Delete the **launch template** and extra security groups.
 
---
 
## 🆚 14. ELB vs ASG — What's the Difference?
 
| Feature | ELB | ASG |
| :--- | :--- | :--- |
| **Main job** | Distributes incoming traffic across servers | Adds/removes servers automatically |
| **Solves** | Overload on one server, failure of one server | Too few or too many servers |
| **Decides** | **Which** server gets the request | **How many** servers exist |
| **Gives** | Load balancing, health checks, single entry point | Elasticity, self-healing, cost saving |
| **Analogy** | Queue manager | HR manager who hires/releases staff |
 
> ELB and ASG are **best friends**. Together they give you a **scalable, highly available, elastic** application.
 
---
 
## 🏗️ 15. Complete Architecture Example
 
```text
                             Internet
                                |
                         +------+-------+
                         |   ALB (DNS)  |   <-- single entry point
                         +------+-------+
                                |
              +-----------------+-----------------+
              |                                   |
      +-------+--------+                  +-------+--------+
      |   AZ: ap-south-1a |               |   AZ: ap-south-1b |
      |  [EC2] [EC2]      |               |  [EC2] [EC2]      |
      +-------------------+               +-------------------+
              \_________________  ________________/
                                \/
                  Auto Scaling Group (min 2, desired 2, max 4)
                  - uses Launch Template (AMI, type, SG, user data)
                  - scales on CPU 50% (target tracking)
                  - replaces unhealthy instances
```
 
> **💡 Real-Life Example (IPL ticket booking site):**  
> On a normal day, 2 servers are enough. When tickets for a big match open, thousands of users arrive at once. The **ASG** quickly launches more servers, and the **ALB** spreads users across them. After the rush, extra servers are removed, so the company pays only for what it used.
 
---
 
## 💰 16. Cost Notes (Simple View)
 
- **ALB/NLB** are charged **per hour** plus usage (data processed/connections).
- **ASG itself is free**. You pay only for the EC2 instances (and other resources) it launches.
- Always set a sensible **Maximum size** to avoid a surprise bill.
- Delete test load balancers and ASGs after practicing.
 
---
 
## ✅ 17. Quick Revision Summary
 
| # | Point |
| :---: | :--- |
| 1 | **Scalability** = ability to grow with load. **Vertical** = bigger server. **Horizontal** = more servers. |
| 2 | **High Availability** = minimal downtime, e.g., run in **multiple AZs**. |
| 3 | **Elasticity** = automatically add **and remove** resources. Example: **ASG**. |
| 4 | **ELB** distributes traffic, improves availability, supports scaling, gives a **single point of access** and HA across AZs. |
| 5 | **ALB** = Layer 7, HTTP/HTTPS, smart routing (web apps). |
| 6 | **NLB** = Layer 4, TCP/UDP, ultra-low latency, static IP (gaming, finance). |
| 7 | **GWLB** = deploy/scale third-party virtual appliances like firewalls. |
| 8 | ELB setup: EC2 + web server → security groups → target group + health checks → create ALB (internet-facing) → test via DNS name. |
| 9 | **ASG** automatically adds/removes EC2s, replaces unhealthy ones, works across AZs, integrates with ELB and saves cost. |
| 10 | ASG capacity: **Min ≤ Desired ≤ Max**. |
| 11 | Policies: **Target tracking, Step, Simple, Scheduled, Predictive**. |
| 12 | ASG creation steps: Launch Template → Create ASG → VPC & Subnets → Attach LB (optional) → Scaling policies → Health checks → Notifications (optional) → Review & Create. |
| 13 | Delete the **ASG first** during cleanup; otherwise it keeps relaunching instances. |
 
---
 
## 🎯 18. Common Interview Questions
 
1. **What is the difference between vertical and horizontal scaling?** Vertical = increase the power of one server. Horizontal = add more servers.
2. **Scalability vs Elasticity?** Scalability = can grow. Elasticity = grows **and shrinks automatically** with demand.
3. **How do you achieve high availability on AWS?** Run resources across multiple AZs behind a load balancer, with an ASG to replace failed instances.
4. **Types of load balancers in AWS?** ALB (L7), NLB (L4), GWLB (L3 appliances), and the legacy Classic LB.
5. **When would you use NLB instead of ALB?** For extreme performance, low latency, TCP/UDP traffic or static IP needs.
6. **What is a target group?** A group of targets (EC2, IPs, Lambda) that the load balancer routes traffic to, with its own health checks.
7. **What happens if a server fails the health check?** The load balancer stops sending traffic to it, and the ASG (with ELB health checks enabled) replaces it.
8. **What are min, desired and max capacity in ASG?** Lowest, current target, and highest number of instances.
9. **What is needed to create an ASG?** A launch template (or launch configuration), VPC/subnets, and capacity/scaling settings. The load balancer is optional.
10. **Does the ASG cost money?** No, you pay only for the resources it launches.
11. **How can you scale before a known traffic spike?** Use scheduled scaling (or predictive scaling).
 
