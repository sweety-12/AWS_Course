# AWS Route 53 — Notes

---

## 🌐 1. The Story: Why Do We Need Route 53?

We have already learned to host a website on **EC2** (or **S3**). Our server gets an **IP address**, for example `192.168.0.1`. A user can open the website by typing that IP address in the browser.

```text
   User's computer  ---------------- 192.168.0.1 ---------------->  [ EC2 / S3 website ]
```

But there are problems:

| Problem | Real-Life Example |
| :--- | :--- |
| Nobody can **remember** numbers like `192.168.0.1` for every website | Remembering everyone's phone number instead of saving names in your contacts |
| IP addresses **change** (e.g., a normal EC2 public IP changes after stop/start) | A friend changes their phone number every month |
| We want **our own brand name**, like `www.myexample.com` | Having a shop name board instead of a plot number |
| We want users **worldwide** to get a **fast** response | One shop in one city serving the whole world slowly |

> **Route 53 solves all of these.** It lets you connect a **friendly domain name** to your servers, and even decide **which server** each user should reach.

> **Note about IPs in the slides:** The slides use `192.168.x.x` addresses as simple examples. Those are **private** IP ranges. On the real internet, your server would have a **public** IP address.

---

## 📖 2. What is DNS?

> **DNS (Domain Name System)** is the internet service that **translates human-friendly domain names** like `www.example.com` **into machine-readable IP addresses**.

> **Default port for DNS service: 53** (this is where the name "Route **53**" comes from).

> **💡 Real-Life Example:**  
> DNS is the **phonebook / contacts app of the internet**. You search for "Raju" (domain name), and the phone gives you the number (IP address) to dial. You don't need to remember the number.

### How DNS Works (From the Slide)

```text
                               +------------------------------------+
   "What is the IP of          |            DNS Server              |
    www.myexample.com ?"       |------------------------------------|
  [ User's computer ] -------> | www.myexample.com  ->  192.168.0.1 |
          ^                    | www.example.com    ->  192.168.0.2 |
          |                    | www.hellloo.com    ->  192.168.0.3 |
          +---- 192.168.0.1 ---+------------------------------------+
          |
          +------ connects to 192.168.0.1 ----->  [ Web server (EC2 / S3) ]
```

1. The user types `www.myexample.com`.
2. The computer asks the **DNS server**: "What's the IP for this name?"
3. The DNS server replies: `192.168.0.1`.
4. The browser connects to that IP and loads the website.

### Behind the Scenes: Full DNS Lookup (Good to Know)

```text
 Browser cache -> OS cache -> ISP's DNS resolver
                                    |
                                    v
                         Root servers  ("who handles .com ?")
                                    |
                                    v
                         TLD servers   ("who handles myexample.com ?")
                                    |
                                    v
              Authoritative name servers  <-- Route 53 lives here!
                                    |
                                    v
                       Answer: IP address 192.168.0.1  (cached for the TTL time)
```

- **Authoritative DNS:** the server that holds the **real, official records** for your domain. Route 53 acts as this.
- **TTL (Time To Live):** how many seconds others may **cache** the answer. A low TTL (60 s) means changes spread faster, and a high TTL (3600 s) means fewer queries.

---

## 🛣️ 3. What is Amazon Route 53?

> **AWS Route 53** is a **scalable DNS service** for **domain registration, traffic routing and health checking** capabilities.

| Capability | Meaning | Real-Life Example |
| :--- | :--- | :--- |
| **Domain registration** | Buy and manage domain names (like `myexample.com`) | Booking a name for your shop at the municipal office |
| **DNS (traffic routing)** | Translate names to IP addresses and **decide where traffic goes** | A **receptionist** who tells each visitor which room to go to |
| **Health checking** | Monitor your servers and **stop sending users to broken ones** | The receptionist checks whether a room is open before sending visitors |

### Two Wishes of a Website Owner (From the Slides)

**Wish 1: "I want to use my own custom domain" → `www.myexample.com`**
Route 53 maps your domain to your EC2 / S3 / Load Balancer.

**Wish 2: "I also want to serve my website globally with low latency"**

```text
       Without smart routing                       With Route 53 (latency-based routing)

     EC2 (Stockholm)  <-- everyone                EC2 (Stockholm)        EC2 (Mumbai)
        ^        ^                                     ^                      ^
        |        |                                     |                      |
 user in Europe  user in Mumbai (slow!)         user in Europe          user in Asia
                                                      \                      /
                                                       \---> Route 53 <-----/
                                                        www.myexample.com
```

You run servers in **two Regions** (e.g., Stockholm and Mumbai) behind the **same domain name**. Route 53 sends each user to the **closest / fastest** one.

> **💡 Real-Life Example:**  
> A pizza chain has outlets in Mumbai and Stockholm and one **common phone number**. When you call, the call centre connects you to **your nearest outlet**, so the delivery is quick.

---

## ⚙️ 4. How Route 53 Works (The 5 Building Blocks)

| # | Step / Component | What It Does | Real-Life Example |
| :---: | :--- | :--- | :--- |
| 1 | **Domain name registration** | Register a domain and point it to Route 53 | Buying the shop name |
| 2 | **Hosted zone creation** | Create a **hosted zone** to manage DNS records for that domain | Opening a **file/folder for your domain** that holds all its records |
| 3 | **DNS records** | Add records (A, CNAME, MX...) to route traffic to endpoints | Entries in the phonebook |
| 4 | **Routing policies** | Choose rules, e.g., **latency-based** or **failover** routing | Rules for the receptionist: "send to the nearest branch" |
| 5 | **Health checks** | Monitor endpoints and **trigger failover** when needed | Checking if a branch is open before directing customers |

```text
  Register domain --> Create hosted zone --> Add records --> Pick routing policy --> Add health checks
  (myexample.com)     (container of records)  (A, CNAME ...)   (latency, failover ...)   (auto-failover)
```

### Hosted Zone (Explained)

A **hosted zone** is a **container for DNS records** of one domain (like `myexample.com`) that tells Route 53 how to respond to DNS queries for that domain.

| Type | Used For |
| :--- | :--- |
| **Public hosted zone** | Answers DNS queries from the **internet** (your public website) |
| **Private hosted zone** | Answers queries only **inside your VPC(s)** (e.g., `db.internal.myexample.com` for internal services) |

When you create a hosted zone, Route 53 automatically creates:
- **NS record:** lists **4 name servers** (like `ns-123.awsdns-45.org`) that are authoritative for your domain.
- **SOA record:** administrative info about the zone.

> ⚠️ If you bought your domain from **another registrar** (GoDaddy, Namecheap...), you must copy Route 53's **4 NS values** into that registrar's **nameserver settings**, otherwise Route 53 will not be used.

---

## 📇 5. Types of DNS Records Supported by Route 53

| Record | Maps | Example (from the slides) | Real-Life Example |
| :--- | :--- | :--- | :--- |
| **A** (IPv4) | A domain name → an **IPv4 address** | `www.google.com` → `12.34.56.78` | Name → house number |
| **AAAA** (IPv6) | A domain name → an **IPv6 address** | `www.example.com` → `2001:db8::1` | Name → the new longer house number format |
| **CNAME** | A domain name → **another domain name** (alias/nickname) | `blog.example.com` → `www.example.com` | "Bunty" is the nickname for "Rahul" |
| **MX** | Directs **mail** to an email server | `example.com` → `mail.example.com` (Priority 10) | The address of the post office that handles your letters |
| **TXT** | Provides **text information** for verification or configuration | `example.com` → `"v=spf1 include:_spf.example.com ~all"` | A notice board entry proving ownership or listing allowed mail senders |
| **NS** | Specifies the **authoritative name servers** for the domain | `example.com` → `ns-123.awsdns-45.org` | Telling people "ask this office for official information" |
| **SRV** | Specifies the **location of services** | `_sip._tcp.example.com` → `10 60 5060 sipserver.example.com` | A directory saying which counter (host + port) offers which service |

### More Details

- **MX priority:** a **lower number** = higher priority. Example: `10 mail1.example.com`, `20 mail2.example.com` (mail2 is the backup).
- **SRV format:** `priority weight port target` → `10 60 5060 sipserver.example.com` means priority 10, weight 60, port 5060, host `sipserver.example.com`.
- **SPF (TXT):** tells receiving mail servers which servers are allowed to send email for your domain.
- Other records you may meet: **SOA** (zone info), **PTR** (IP → name, reverse lookup), **CAA** (which certificate authorities may issue SSL certificates).

### ⭐ Route 53 Special: Alias Record

An **Alias** record is a Route 53-specific record type that points a name to **AWS resources** (ELB, CloudFront, S3 website endpoint, API Gateway, etc.).

| Feature | **CNAME** | **Alias** |
| :--- | :--- | :--- |
| Can be used at the **root/apex domain** (`example.com`)? | ❌ **No** | ✅ **Yes** |
| Points to | Any domain name | **AWS resources** (and other records in the same hosted zone) |
| DNS query charges | Charged | **Free** for queries to AWS resources |
| Notes | Standard DNS | Understands changes in AWS resource IPs automatically |

> **💡 Real-Life Example:**  
> A load balancer's IP addresses keep changing. A **CNAME/Alias** is like pointing to the shop's **name** instead of its street number, so even if the shop moves its counters, you still reach it. **Alias** additionally works for the "bare" domain `example.com`.

---

## 🧭 6. Routing Policies

A **routing policy** tells Route 53 **how to answer** DNS queries when you have more than one possible answer.

| Policy | How It Works | When to Use | Real-Life Example |
| :--- | :--- | :--- | :--- |
| **Simple** | One record, one (or several random) values | One server, a basic website | A single phone number |
| **Weighted** | Split traffic by percentages (e.g., 80% / 20%) | **A/B testing**, gradual rollouts (canary) | Sending 20% of customers to a new counter to test it |
| **Latency-based** | Sends users to the Region with the **lowest latency** | **Global apps, fast response** | Call centre connecting you to the **nearest** outlet |
| **Failover** | **Primary** server normally; **secondary** if the primary fails a health check | **Disaster recovery**, high availability | A backup generator that starts when power fails |
| **Geolocation** | Routes by the **user's country/continent** | Language/legal content, regional licensing | Indian customers see the Indian site, European customers see the EU site |
| **Geoproximity** | Routes by **geographic distance**, with adjustable bias | Shift traffic towards/away from a Region | Expanding/shrinking an outlet's delivery area |
| **Multivalue answer** | Returns **up to 8 healthy** records randomly | Simple load balancing with health checks | A list of phone numbers; the caller tries healthy ones |

> **Latency vs Geolocation:** *Latency* = "which Region is fastest for you?" (based on network speed). *Geolocation* = "which country are you in?" (based on location, even if another Region is faster).

### Visual: Weighted and Failover

```text
 Weighted:                              Failover:
 Route 53 --80%--> Server A (old)       Route 53 --> PRIMARY (healthy) -----> normal traffic
          --20%--> Server B (new)                |
                                                 +-- if health check FAILS --> SECONDARY (backup)
```

---

## ❤️ 7. Health Checks

> **Health checks** **monitor your applications and web resources**, and **direct DNS queries to healthy resources**.

- Route 53 **sends requests** (HTTP/HTTPS/TCP) to your endpoint **from multiple locations** around the world at a set interval (e.g., every 30 seconds, or 10 seconds for fast checks).
- If the endpoint **fails several times in a row** (the *failure threshold*), it's marked **unhealthy**.
- With **failover**, **weighted**, **latency** or **multivalue** policies attached to the health check, Route 53 **stops returning the unhealthy IP** and returns a healthy one.
- You can also create **CloudWatch alarms** on health checks to be notified (e.g., via SNS email).

| Type | Monitors |
| :--- | :--- |
| **Endpoint** | A specific IP/domain (e.g., your EC2) |
| **Calculated** | A combination of other health checks |
| **CloudWatch alarm** | The state of a CloudWatch alarm (e.g., for private resources) |

> **💡 Real-Life Example:**  
> An airline's website has a primary server in Mumbai and a backup in Singapore. If Mumbai's server crashes at 2 AM, the health check detects it within a minute or two, and Route 53 starts directing customers to Singapore, so **nobody has to wake up** to fix DNS.

---

## 🧰 8. Other Route 53 Features (From the Slides)

| Feature | What It Does | Real-Life Example |
| :--- | :--- | :--- |
| **Domain names** | A domain is the name, such as `example.com`, that your users use to access your application | Your shop's brand name |
| **Hosted zones** | Specify how Route 53 responds to DNS queries for a domain such as `example.com` | The rule book for that name |
| **Health checks** | Monitor applications and web resources, and direct DNS queries to healthy resources | A manager checking that every counter is open |
| **Traffic Flow** | A **visual tool** to create **policies for multiple endpoints in complex configurations** | A drag-and-drop **flowchart** of routing rules (latency + failover + weighted combined) |
| **Resolver** | **Route DNS queries between your VPCs and your network** (hybrid cloud, on-premises ↔ AWS) | A translator between the office network and the AWS network |

---

## ⭐ 9. Benefits and Features

| Benefit | Explanation |
| :--- | :--- |
| **Highly available and reliable** | Built on AWS's highly available infrastructure. **Distributed DNS servers** ensure you can consistently route end users to your application |
| **Designed for use with other AWS services** | Map domain names to **EC2 instances, S3 buckets, CloudFront distributions** and other AWS resources |
| **Simple** | Quickly sign up, and Route 53 can start answering DNS queries **within minutes** |
| **Flexible** | Routes traffic based on **multiple criteria**, such as **endpoint health, geographic location and latency** |

---

## 🏢 10. Use Cases

| Use Case | How Route 53 Helps | Real-Life Example |
| :--- | :--- | :--- |
| **Hosting websites** | Manage domain names and route traffic to web applications | `www.mybakery.in` → EC2/S3/CloudFront |
| **Load balancing** | Distribute traffic across multiple endpoints with **weighted or latency-based** routing | 50/50 split between two servers |
| **Disaster recovery** | Use **health checks and failover routing** for high availability | Switch to a backup site when the main site is down |
| **Multi-Region deployments** | Route traffic to the **closest Region** for low latency | Users in Europe → Stockholm, users in Asia → Mumbai |
| **Global traffic management** | **Traffic Flow** builds sophisticated routing for resources in **multiple AWS and non-AWS locations** | A company with servers in AWS and its own data centres |
| **Alias to AWS resources** | **Alias records** map your **zone apex** (`example.com`) or a **subdomain** to AWS resources such as **ELB load balancers, CloudFront distributions or S3 website buckets** | `example.com` → Application Load Balancer |
| **Hybrid DNS** | **Resolver** connects DNS between VPCs and on-premises networks | Office servers resolving AWS private names |

---

## 🧪 11. Practical 1 — Launch Web Servers (Userdata Script)

We need **web servers** to point our domain at. We'll use the Apache **userdata script** from the slides.

### The Userdata Script

```bash
#!/bin/bash
sudo yum update -y

# Install Apache web server (httpd)
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd

# Create a simple HTML file to verify the web server is running
echo "<html><h1>Welcome to Apache Web Server on Amazon Linux!</h1></html>" > /var/www/html/index.html
```

### Steps

1. **EC2 → Launch instance** in **Mumbai (`ap-south-1`)**:
   - Name `web-mumbai`, Amazon Linux, `t2.micro`/`t3.micro`, key pair.
   - **Security group:** allow **HTTP (80)** and SSH (22).
   - **Advanced details → User data:** paste the script above.
   - **Tip:** to tell servers apart later, change the `echo` line text to say **"Mumbai"**.
2. Repeat in **Stockholm (`eu-north-1`)**: name `web-stockholm`, same settings, and change the page text to **"Stockholm"**.
3. Wait for both to be **Running**. Open `http://<public-ip>` for each. You see the welcome page ✅.
4. **(Recommended) Allocate an Elastic IP** for each server (**EC2 → Elastic IPs → Allocate → Associate**), because a normal public IP **changes after stop/start**, which would break your DNS record.

> ⚠️ Elastic IPs and public IPv4 addresses can cost money. Release them during clean-up.

---

## 🧪 12. Practical 2 — Register a Domain, Create a Hosted Zone, and Add an A Record

> ⚠️ **Cost warning:** Registering a domain **costs real money** (charged yearly, usually non-refundable). A hosted zone has a small monthly fee, and Route 53 has **no free tier** (see Section 15). If you only want to learn, you can **use a domain you already own**, or choose a cheap domain extension and delete the hosted zone the same day.

### Option A — Register a New Domain in Route 53

1. **Route 53 → Registered domains → Register domains.**
2. Type the name you want (e.g., `myexample`) → choose an extension (`.com`, `.in`, `.click`...) → **Select → Proceed to checkout**.
3. Fill in the **contact details**, keep **privacy protection** ON, accept the terms and **complete the purchase**.
4. Verify the **email** you receive (ICANN requires it). Registration can take from minutes to a few hours.
5. A **public hosted zone** is **created automatically** for the domain.

### Option B — Domain Bought Elsewhere (GoDaddy, Namecheap...)

1. **Route 53 → Hosted zones → Create hosted zone.**
2. **Domain name:** `myexample.com` → **Type: Public hosted zone** → **Create**.
3. Open the zone and copy the **4 values of the NS record** (e.g., `ns-123.awsdns-45.org`).
4. Log in to your **registrar** and replace the domain's **nameservers** with those 4 values.
5. Wait for propagation (usually minutes, up to 24-48 hours).

### Add an A Record (Point `www` to your Server)

1. **Route 53 → Hosted zones →** click your domain → **Create record**.
2. **Record name:** `www` (so the full name is `www.myexample.com`)
3. **Record type:** `A - Routes traffic to an IPv4 address...`
4. **Value:** the **Elastic IP** of `web-mumbai`
5. **TTL:** `300` seconds (use `60` while testing)
6. **Routing policy:** `Simple routing` → **Create records**.

### Test It

```bash
nslookup www.myexample.com
# or
dig www.myexample.com
```

You should see your server's IP in the answer. Then open `http://www.myexample.com` in the browser → the Apache welcome page ✅.

> **Common issues:** If it doesn't work, check: (1) the **NS records** at the registrar (Option B), (2) DNS cache/TTL (try again in a few minutes or use `dig @8.8.8.8 www.myexample.com`), (3) the EC2 **security group** allows HTTP 80, (4) you typed `http://` (not `https://`, since we haven't set up SSL).

---

## 🧪 13. Practical 3 — Alias Record to a Load Balancer / CloudFront / S3

Instead of a raw IP, point your domain to an **AWS resource** with an **Alias record**. This is the best practice, because IPs of load balancers change.

### Steps (Example: Application Load Balancer)

1. Make sure you have an **ALB** (see the ELB notes).
2. **Hosted zone → Create record.**
3. **Record name:** leave **empty** for the root domain (`myexample.com`) or enter `app` for `app.myexample.com`.
4. **Record type:** `A`.
5. Turn **Alias** **ON**.
6. **Route traffic to:** *Alias to Application and Classic Load Balancer* → choose the **Region** → choose your **load balancer** from the list.
7. **Evaluate target health:** *Yes* (recommended).
8. **Create records**, then test in the browser.

**Same idea for other targets:** CloudFront distribution, S3 website endpoint (the bucket name must match the domain name), API Gateway, Elastic Beanstalk.

### CNAME Example

To make `blog.myexample.com` point to `www.myexample.com`:
**Create record → name `blog` → type `CNAME` → value `www.myexample.com` → Create.**

---

## 🧪 14. Practical 4 — Latency-Based Routing (Global Low Latency)

**Goal:** Users in Europe get the **Stockholm** server, and users in Asia get the **Mumbai** server, using the **same name** `www.myexample.com`.

```text
                         www.myexample.com
                                |
                           [ Route 53 ]  -- latency routing --
                            /          \
                           v            v
              EC2 Stockholm (eu-north-1)   EC2 Mumbai (ap-south-1)
```

### Steps

1. **Delete or edit** the earlier simple `www` A record (you can't mix simple and latency records for the same name).
2. **Create record #1:**
   - Name: `www`, Type: `A`
   - Value: **Mumbai server IP**
   - Routing policy: **Latency**
   - **Region:** `Asia Pacific (Mumbai) ap-south-1`
   - **Record ID:** `mumbai`
   - (Optional) attach a **health check** (Practical 5)
3. **Create record #2:**
   - Name: `www`, Type: `A`
   - Value: **Stockholm server IP**
   - Routing policy: **Latency**
   - **Region:** `Europe (Stockholm) eu-north-1`
   - **Record ID:** `stockholm`
4. **Test:**
   - From a computer in India → the page says **Mumbai**.
   - From Europe (or via a VPN to Europe) → the page says **Stockholm**.
   - **Without travelling:** open **AWS CloudShell** in the Stockholm Region and run `curl http://www.myexample.com`, then do the same in the Mumbai Region. (CloudShell availability depends on the Region.) You'll see different pages.

> **💡 Real-Life Example:**  
> A streaming start-up with users in India and Europe cut page load time by serving each user from the nearest Region while keeping **one domain name**.

### Bonus: Weighted Routing (A/B Test)

- Create two `A` records named `www`, policy **Weighted**, with **Weight 80** and **Weight 20** (different Record IDs). About 80% of DNS answers go to the first server and 20% to the second. Refresh/`dig` repeatedly to see the pattern.

---

## 🧪 15. Practical 5 — Failover Routing with a Health Check

**Goal:** Mumbai is the **primary**. If it goes down, Route 53 switches to **Stockholm** automatically.

```text
              www.myexample.com
                      |
                 [ Route 53 ] <---- Health check pings Mumbai every 30 s
                  /        \
        PRIMARY  /          \  SECONDARY
        (Mumbai)              (Stockholm)
        healthy -> used       used only if primary is unhealthy
```

### Step A — Create a Health Check

1. **Route 53 → Health checks → Create health check.**
2. **Name:** `mumbai-web-check`
3. **What to monitor:** *Endpoint*
4. **Specify endpoint by:** *IP address* → enter the **Mumbai Elastic IP**
5. **Protocol:** `HTTP`, **Port:** `80`, **Path:** `/`
6. **Advanced configuration:** Request interval `30 seconds` (standard), Failure threshold `3`
7. **Next** → (optional) create an **SNS alarm** to get an email → **Create health check**.
8. After a minute the status becomes **Healthy** ✅.

### Step B — Create Failover Records

1. **Delete** previous `www` records (or use a fresh name like `app`).
2. **Record 1 (Primary):**
   - Name `www`, Type `A`, Value = **Mumbai IP**
   - Routing policy: **Failover** → **Failover record type: Primary**
   - **Health check:** `mumbai-web-check`
   - Record ID: `primary-mumbai`
3. **Record 2 (Secondary):**
   - Name `www`, Type `A`, Value = **Stockholm IP**
   - Routing policy: **Failover** → **Failover record type: Secondary**
   - Record ID: `secondary-stockholm`

### Step C — Test the Failover

1. Open `http://www.myexample.com` → shows the **Mumbai** page ✅.
2. In EC2, **stop the Mumbai instance** (or stop Apache with `sudo systemctl stop httpd`).
3. In **Health checks**, watch `mumbai-web-check` become **Unhealthy** (after roughly interval × failure threshold, about 1.5 minutes).
4. Wait for DNS caches to expire (the record **TTL**, e.g., 60 s) and refresh → the page now shows **Stockholm** ✅.
5. Start the Mumbai server again → once healthy, traffic returns to Mumbai.

> **Failover time = health check detection time + DNS TTL.** Use a lower TTL (e.g., 60 s) and a shorter check interval for faster failover (this may cost more).

---

## 🧹 16. Clean Up (Important: Route 53 Has Ongoing Charges)

1. **Delete DNS records** you created (not the default NS and SOA records).
2. **Delete health checks.**
3. **Delete the hosted zone** (it must contain only the default NS and SOA records).
4. **Domain registration:** you cannot "refund" it. You can turn **auto-renew OFF** (Registered domains → your domain → disable auto-renew) so you aren't charged next year.
5. **EC2:** terminate instances and **release Elastic IPs** in both Regions.

---

## 💰 17. Route 53 Billing Summary

> **Billable components** include **hosted zones, DNS queries, health checks, domain registration and traffic policies.**
> Costs vary based on **usage and the type of configuration** (e.g., **standard vs advanced** routing policies).
> **Free Tier:** Route 53 **does not include a free tier**, so charges start as soon as you use its services.

| Component | How It Is Charged |
| :--- | :--- |
| **Hosted zones** | A fixed amount **per hosted zone per month** |
| **DNS queries** | Per **million queries** (standard queries; latency, geo and others cost more; **alias queries to AWS resources are free**) |
| **Health checks** | **Per health check per month** (more for HTTPS, string matching, fast interval, or non-AWS endpoints) |
| **Domain registration** | **Per year**, depends on the extension (.com, .in...) |
| **Traffic policies (Traffic Flow)** | Per policy record per month |

*(Prices change by time and Region. Check the current Route 53 pricing page before starting.)*

> **💡 Real-Life Example:**  
> It's like a **phone connection**: a monthly rental (hosted zone), a charge per call (queries), a yearly fee for keeping your number (domain), and extra charges for premium services (health checks, traffic policies).

---

## ✅ 18. Quick Revision Summary

| # | Point |
| :---: | :--- |
| 1 | **DNS** converts domain names (`www.example.com`) to IP addresses. **DNS port = 53**, hence "Route 53". |
| 2 | **Route 53** = scalable **DNS** service for **domain registration, traffic routing and health checking**. |
| 3 | Setup flow: **register domain → create hosted zone → add DNS records → set routing policy → add health checks**. |
| 4 | **Hosted zone** = container for a domain's records (public or private). NS and SOA are created automatically. |
| 5 | **Records:** A (IPv4), AAAA (IPv6), CNAME (name → name), MX (mail, with priority), TXT (verification/SPF), NS (name servers), SRV (service location). |
| 6 | **Alias** record works at the root domain, targets AWS resources, and DNS queries to AWS resources are free. **CNAME cannot be used at the root.** |
| 7 | **Routing policies:** Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multivalue. |
| 8 | **Health checks** monitor endpoints and direct queries to healthy resources (enable **failover**). |
| 9 | **Traffic Flow** = visual policy editor. **Resolver** = DNS between VPCs and on-premises networks. |
| 10 | **Benefits:** highly available and reliable, integrated with AWS, simple, flexible. |
| 11 | **Use cases:** hosting websites, load balancing, disaster recovery, multi-Region low latency, global traffic management, alias to AWS resources. |
| 12 | **Billing:** hosted zones, queries, health checks, domain registration, traffic policies. **No free tier.** |
| 13 | Use **Elastic IPs** (or Alias to a load balancer) so DNS records don't break when the IP changes. |
| 14 | **Failover time** = health check detection + **TTL**. |

---

## 🎯 19. Common Interview Questions

1. **What is Route 53?** AWS's highly available, scalable DNS service that also offers domain registration, traffic routing policies and health checks.
2. **Why is it called Route 53?** DNS uses port 53.
3. **What is a hosted zone?** A container of DNS records for a domain that defines how Route 53 answers queries for it (public or private).
4. **Public vs private hosted zone?** Public answers internet queries. Private answers only from within associated VPCs.
5. **CNAME vs Alias?** CNAME maps a name to another name and cannot be used at the root domain. Alias maps to AWS resources, works at the root domain, and queries to AWS resources are free.
6. **Name some routing policies and when to use them.** Simple (single resource), Weighted (A/B tests, canary), Latency (lowest latency Region), Failover (active-passive DR), Geolocation (by country), Geoproximity (by distance, with bias), Multivalue (multiple healthy IPs).
7. **How does failover routing work?** A health check monitors the primary. If it fails, Route 53 returns the secondary record.
8. **What is TTL?** How long resolvers may cache a DNS answer. It impacts how fast changes and failovers take effect.
9. **What does an MX record do?** It tells where to deliver email for a domain, with priority numbers (lower = preferred).
10. **What is the purpose of a TXT record?** To store text for verification and configuration (domain ownership proofs, SPF/DKIM for email).
11. **I bought my domain from GoDaddy. How do I use Route 53?** Create a hosted zone, then update the domain's nameservers at GoDaddy to the 4 NS values from Route 53.
12. **What does Route 53 Resolver do?** It handles DNS queries between VPCs and on-premises networks (hybrid DNS).
13. **Does Route 53 have a free tier?** No. Charges apply from the start (hosted zones, queries, health checks, domains).
14. **How do you serve users globally with low latency?** Deploy in multiple Regions and use latency-based routing (optionally with health checks), or use CloudFront.
