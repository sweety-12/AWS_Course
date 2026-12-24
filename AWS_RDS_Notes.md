# AWS RDS — Revision Notes

---

## 🗂️ 1. First, What is a Relational Database?

A **relational database** stores data in **tables** made of **rows** and **columns**, like an Excel sheet. Tables can be linked to each other using keys, and you talk to the database using **SQL** (Structured Query Language).

**Example table (from the slide):**

| Firstname | Lastname | City | Contact |
| :--- | :--- | :--- | ---: |
| Paul | Philips | London | 39899829 |
| Raju | Sharma | Ranchi | 90890288 |
| Keto | Leri | Tokyo | 50505005 |
| Sham | Sha | Delhi | 602020 |

- **Column** = a field (e.g., `City`)
- **Row** = one record (e.g., Raju Sharma from Ranchi)
- **Table** = collection of rows (e.g., a `customers` table)

```sql
-- Example: find all customers from Delhi
SELECT * FROM customers WHERE City = 'Delhi';
```

> **💡 Real-Life Example:**  
> Think of the **register at a school office**: one register for students, one for teachers, one for fees. Each row is one person, and a student ID connects the student register with the fee register. A relational database is a very fast, very organized digital version of this.

### Why Relational Databases?

- **Structured data** with a fixed format (names, orders, payments)
- **Strong data integrity**: rules and relationships keep data correct
- **Transactions (ACID):** either the whole operation succeeds or nothing changes. For example, when transferring ₹500, money is deducted from A **and** added to B, or **neither** happens.

---

## ☁️ 2. What is AWS RDS?

> **AWS RDS (Relational Database Service)** is a **managed database service** that **simplifies database setup, operation and scaling**.
>
> **Purpose:** It handles **administrative tasks** like **backups, patching, monitoring and scaling**, so you can focus on your application and not on running the database.

> **💡 Real-Life Example:**  
> Cooking at home vs ordering from a **tiffin/cloud kitchen**.  
> - **Installing MySQL yourself on EC2** = you buy groceries, cook, wash the dishes and clean the kitchen.  
> - **RDS** = the food arrives ready. You just eat (use the database). The kitchen staff (AWS) takes care of the rest.

### Who Does What?

| Task | Self-managed DB on EC2 | AWS RDS |
| :--- | :---: | :---: |
| Buying/maintaining hardware | AWS (EC2) | AWS |
| Installing the DB software | **You** | AWS ✅ |
| OS patches and DB version patches | **You** | AWS ✅ |
| Taking backups | **You** | AWS ✅ (automatic) |
| High availability / failover setup | **You** | AWS ✅ (tick Multi-AZ) |
| Monitoring | **You** | AWS ✅ (CloudWatch) |
| Designing tables, writing queries, tuning queries | You | **You** |
| Managing users and app access | You | **You** |

> ⚠️ **Note:** With RDS you **cannot SSH** into the underlying server or access the operating system. AWS manages that part. You connect to the database using a **hostname (endpoint)** and port.

---

## 🧰 3. Database Engines Supported by RDS

When you create an RDS database, you choose an **engine** (the database software):

| Engine | Short Note | Default Port |
| :--- | :--- | :---: |
| **Amazon Aurora (MySQL compatible)** | AWS's own high-performance cloud database, works like MySQL | 3306 |
| **Amazon Aurora (PostgreSQL compatible)** | AWS's own, works like PostgreSQL | 5432 |
| **MySQL** | Popular open-source database | 3306 |
| **MariaDB** | Open-source fork of MySQL | 3306 |
| **PostgreSQL** | Powerful open-source database | 5432 |
| **Oracle** | Commercial enterprise database | 1521 |
| **Microsoft SQL Server** | Microsoft's commercial database | 1433 |
| **IBM Db2** | IBM's enterprise database | 50000 |

> **💡 Real-Life Example:**  
> - A startup building a web app → **MySQL / PostgreSQL**  
> - A bank with old Oracle-based software → **Oracle**  
> - A company with .NET applications → **SQL Server**  
> - A company needing high speed + scale on the cloud → **Aurora**

---

## 🚀 4. Amazon Aurora

**Aurora** is AWS's **cloud-built** relational database. It is compatible with **MySQL** and **PostgreSQL**, so your existing apps work with little or no change, but it is **faster and more resilient**.

### Aurora Offers

| Feature | Meaning | Real-Life Example |
| :--- | :--- | :--- |
| **Up to 5x throughput of MySQL** (and **3x of PostgreSQL**) | Handles far more requests per second | A sports car vs a normal car on the same road |
| **Up to 128 TB autoscaling SSD storage** | Storage grows automatically as data grows. No need to pre-plan disk size | An elastic bag that expands as you add items |
| **Six-way replication across three AZs** | Six copies of your data across three Availability Zones | Keeping 6 copies of an important document in 3 different buildings |
| **Up to 15 read replicas, replica lag under 10 ms** | Many read-only copies with almost no delay | 15 extra counters showing the same up-to-date information |
| **Automatic monitoring with failover** | If the main instance fails, another is promoted quickly | A backup generator that starts by itself |

```text
              Aurora Cluster (one shared storage layer)
   +-----------+     +-----------+     +-----------+
   |  AZ a     |     |  AZ b     |     |  AZ c     |
   | [Writer]  |     | [Reader]  |     | [Reader]  |   <-- up to 15 readers
   +-----+-----+     +-----+-----+     +-----+-----+
         \                 |                 /
          \_______ Shared storage: 6 copies across 3 AZs _______/
```

### RDS (MySQL/PostgreSQL) vs Aurora (Quick View)

| Point | RDS MySQL/PostgreSQL | Aurora |
| :--- | :--- | :--- |
| Storage | You choose size (can autoscale up to a limit) | Auto-grows up to 128 TB |
| Copies of data | Standby copy only if Multi-AZ | 6 copies across 3 AZs by default |
| Read replicas | Up to 15 on most engines | Up to 15, with very low lag |
| Performance | Standard | Higher |
| Cost | Lower | Usually somewhat higher |

---

## ⭐ 5. Benefits of Using RDS

| Benefit | What It Means | Real-Life Example |
| :--- | :--- | :--- |
| **High availability and fault tolerance** | Database stays available even if hardware/AZ fails | A hospital with backup power |
| **Vertical and horizontal scaling** | Vertical = bigger instance. Horizontal = add read replicas | Buying a bigger shop vs opening branch counters |
| **Automated backups and recovery** | Daily backups + logs allow restoring to a point in time | Auto-backup of your phone every night |
| **Read replicas for read performance** | Extra read-only copies share the read load | Photocopies of a popular notice board |
| **Multi-AZ setup for DR (Disaster Recovery)** | A standby copy in another AZ takes over on failure | A twin office in another city |
| **Cost-effectiveness** | Pay as you go, no hardware or DBA setup costs | Renting an office instead of buying one |

---

## 🧩 6. RDS Features at a Glance

| Feature | How It Works | Purpose |
| :--- | :--- | :--- |
| **Multi-AZ Deployment** | **Synchronous** replication to a standby in a different AZ, with **automatic failover** | High availability and fault tolerance |
| **Read Replicas** | **Asynchronous** replication to read-only instances in the **same or different Regions** | Horizontal scaling for read-heavy workloads |
| **Automated Backups** | **Daily backups** plus transaction logs for **point-in-time recovery** | Data durability and recovery |
| **Manual Snapshots** | User-initiated snapshots **stored indefinitely** | Long-term storage and recovery options |
| **VPC and Security Groups** | Network isolation and traffic control within a VPC | Network security and restricted access |
| **CloudWatch, Enhanced Monitoring, Performance Insights** | Real-time monitoring, OS-level metrics and query analysis | Performance optimization and troubleshooting |
| **Encryption and IAM** | **KMS-based** encryption for storage, **SSL/TLS** for data in transit, **IAM** access control | Data security and access management |

---

## 🧪 7. Practical 1 — Create an RDS MySQL Database and Connect an App (EC2 + Docker + Node.js)

### Architecture

```text
        Internet
           |
           v   HTTP :80
   +----------------+   MySQL :3306    +--------------------+
   | EC2 instance   | ---------------> |  RDS MySQL         |
   | Docker:        |                  |  (managed database)|
   | Node.js app    |                  |  endpoint:         |
   +----------------+                  |  xxx.rds.amazonaws |
                                       +--------------------+
```

> **💡 Real-Life Example:**  
> The **EC2 + Node.js app** is the *shop counter* where customers come. The **RDS database** is the *back-office ledger room*. The shopkeeper (app) looks into the ledger (DB) whenever a customer asks for something.

### Part A — Create the RDS MySQL Instance

1. Go to **AWS Console → RDS → Databases → Create database**.
2. Choose **Standard create**.
3. **Engine type:** **MySQL**.
4. **Templates:** **Free tier** (uses a small, free-tier eligible instance).
5. **Settings:**
   - **DB instance identifier:** `my-rds-demo`
   - **Master username:** `admin`
   - **Master password:** set a password (use letters and numbers only, no special characters, to keep it simple) and confirm it.
6. **Instance configuration:** keep the default free-tier class (e.g., `db.t3.micro`).
7. **Storage:** keep defaults (e.g., 20 GiB gp2/gp3).
8. **Connectivity:**
   - **Public access:** **Yes** (so we can reach it from a local machine or any server).
   - **VPC security group:** **Create new** → name it `rds-mysql-sg`.
9. Leave the rest as default → click **Create database**.
10. Wait until the **Status** becomes **Available** (about 5–10 minutes).
11. Open the DB → **Connectivity & security** tab → copy the **Endpoint** (hostname), e.g., `my-rds-demo.abc123xyz.ap-south-1.rds.amazonaws.com`. Port is **3306**.

### Part B — Open the Security Group (Port 3306)

1. Go to **EC2 → Security Groups** → select `rds-mysql-sg` → **Inbound rules → Edit inbound rules → Add rule**.
2. **Type:** `MYSQL/Aurora` (port **3306**), **Source:** `0.0.0.0/0` (anywhere), as shown in the course.
3. **Save rules.**

> ⚠️ **Security warning:** "Public access = Yes" plus "3306 from anywhere" is **only for practice**. In real projects, keep the database **private** and allow port 3306 **only from your application's security group**:
> ```text
> Type: MYSQL/Aurora   Port: 3306   Source: <security group of the EC2 app>
> ```
> Never expose a production database to the whole internet.

### Part C — Launch an EC2 Instance and Install Docker

1. Launch an EC2 instance (Amazon Linux, `t2.micro`/`t3.micro`). In its security group, allow **SSH (22)** and **HTTP (80)**.
2. Connect via SSH / EC2 Instance Connect and run:

```bash
sudo yum install -y docker
sudo service docker start
sudo usermod -aG docker ec2-user
sudo docker pull philippaul/node-mysql-app:02
```

| Command | What It Does |
| :--- | :--- |
| `sudo yum install -y docker` | Installs Docker |
| `sudo service docker start` | Starts the Docker service |
| `sudo usermod -aG docker ec2-user` | Lets `ec2-user` run Docker without `sudo` (takes effect after you log out and log back in) |
| `sudo docker pull philippaul/node-mysql-app:02` | Downloads the demo **Node.js + MySQL** app image |

> **What is Docker?** A tool that packages an app with everything it needs into a **container**, so it runs the same everywhere. Think of it as a **tiffin box** that holds a complete, ready-to-eat meal.

### Part D — Test the Database Connection from EC2 (MySQL Client)

Run a temporary MySQL client container and connect to RDS (replace the host with **your RDS endpoint**):

```bash
docker run -it --rm mysql:8.0 mysql -h <your-rds-endpoint> -u admin -p
```

(The slide shows the example host `db.example.com`. Use your real endpoint.) Enter the password when asked. If you see the `mysql>` prompt, the connection works ✅. Try:

```sql
SHOW DATABASES;
CREATE DATABASE demo;
USE demo;
CREATE TABLE customers (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50), city VARCHAR(50));
INSERT INTO customers (name, city) VALUES ('Raju', 'Ranchi'), ('Sham', 'Delhi');
SELECT * FROM customers;
EXIT;
```

(If you get a timeout, the security group or "public access" setting is wrong.)

### Part E — Run the Node.js Application

```bash
docker run --rm -p 80:3000 \
  -e DB_HOST="your-db-hostname" \
  -e DB_USER="your-db-username" \
  -e DB_PASSWORD="your-db-password" \
  -d philippaul/node-mysql-app:02
```

| Option | Meaning |
| :--- | :--- |
| `--rm` | Remove the container automatically when it stops |
| `-p 80:3000` | Map **EC2 port 80** to the **container's port 3000** (where the Node app listens) |
| `-e DB_HOST=...` | Pass the **RDS endpoint** to the app as an environment variable |
| `-e DB_USER=...` | Database username (`admin`) |
| `-e DB_PASSWORD=...` | Database password |
| `-d` | Run in the **background** (detached) |
| `philippaul/node-mysql-app:02` | The image to run |

If Docker says "permission denied", add `sudo` in front, or log out and log in again after the `usermod` step.

### Part F — Test the Application

1. Copy the **EC2 public IP**.
2. Open `http://<EC2-public-ip>` in a browser.
3. The app loads and talks to the RDS database ✅.
4. Check running containers: `docker ps`. If the page doesn't load, check logs: `docker logs <container-id>`.

### Part G — Clean Up (Very Important)

1. **Delete the RDS instance:** RDS → Databases → select → **Actions → Delete**. For practice, **untick** "Create final snapshot" and **untick** "Retain automated backups", then confirm.
2. **Terminate the EC2 instance.**
3. Delete extra security groups.

> ⚠️ A running RDS instance **keeps costing money**, even when idle. You can **Stop** an instance temporarily, but AWS **automatically restarts** it after 7 days. Delete it when you are done.

---

## 🛡️ 8. RDS Multi-AZ (High Availability)

> **Multi-AZ** keeps a **standby copy** of your database in a **different Availability Zone**. Data is copied **synchronously** (at the same moment as the write). If the primary fails, RDS **automatically fails over** to the standby.

```text
                       Region (Mumbai)
   +---------------------+          +---------------------+
   |        AZ a         |          |        AZ b         |
   |  [ Primary DB ]     | -------> |  [ Standby DB ]     |
   |  Read + Write       |  SYNC    |  No read access     |
   +----------+----------+ replication +-------------------+
              ^
              |  Read/write
          [ Clients / App ]    (connects to ONE endpoint name)
```

### Key Points

- **Purpose:** High availability, fault tolerance and disaster recovery, **not performance**.
- The **standby does not serve reads** in the classic Multi-AZ setup. It only waits to take over.
- Your app uses **one DNS endpoint**. During failover, the endpoint automatically points to the new primary (usually in about 1–2 minutes), so **no code change** is needed.
- Failover happens automatically if there is an AZ outage, a primary instance failure, storage failure, or during maintenance (patching, instance changes).
- Backups can be taken from the standby, reducing load on the primary.

> **💡 Real-Life Example:**  
> A news channel has a **live studio** and a **backup studio** in another building, both receiving the exact same feed. If the main studio loses power, the broadcast switches to the backup within moments, and viewers keep watching with the same channel number (endpoint).

### Multi-AZ DB Cluster (Second Slide Diagram)

The second Multi-AZ diagram shows the newer **Multi-AZ DB cluster** style: **one Writer instance** and **two Reader instances** in **three different AZs**.

```text
        +--------- AZ a ---------+
        |    [ Writer DB ]       |  <-- Read/Write
        +-----------+------------+
          replicate |        | replicate
        +-----------v--+  +--v-----------+
        |  AZ b        |  |   AZ c       |
        | [Reader DB]  |  |  [Reader DB] |  <-- Read access
        +--------------+  +--------------+
```

- The two reader instances are **standbys that can also serve read traffic**, so you get **high availability + extra read capacity**.
- Failover is typically faster than classic Multi-AZ.
- Aurora works in a similar way (writer + readers across AZs, with shared storage).

---

## 📖 9. RDS Read Replicas

> A **Read Replica** is a **read-only copy** of your database, kept up to date using **asynchronous replication** (a slight delay is possible). It can be in the **same Region or a different Region** (cross-Region).

```text
   Region A                                          Region B
  +--------------------+     async replication    +--------------------+
  |  RDS DB instance   | -----------------------> |  RDS read replica  |
  |  (Read / Write)    |                          |  (Read only)       |
  +---------+----------+                          +---------+----------+
            ^                                               ^
     Clients (read + write)                         Clients (read only)
```

### Key Points

- **Purpose:** **Horizontal scaling for read-heavy workloads** and lower latency for users in other Regions.
- The replica is **read-only**. Writes must go to the primary.
- Each replica has **its own endpoint**. Your application must be coded to send **read queries** to replicas and **write queries** to the primary.
- Up to **15 replicas** on most engines (Aurora: up to 15 as well, with very low lag).
- A replica can be **promoted** to a standalone database (useful for disaster recovery or migration).
- Because replication is **asynchronous**, a replica can be a little behind (replica lag).

> **💡 Real-Life Example:**  
> A popular **online news site** has millions of readers but only a few editors writing articles. The editors use the main database (writes). Readers are served from **read replicas**, so the main database isn't overloaded. A replica in another country (multi-Region) gives faster reading for readers there.

---

## ⚖️ 10. Multi-AZ vs Read Replicas (Very Common Question!)

| Feature | **Multi-AZ** | **Read Replica** |
| :--- | :--- | :--- |
| **Main goal** | **High availability / disaster recovery** | **Read scaling / performance** |
| **Replication** | **Synchronous** | **Asynchronous** |
| **Can serve reads?** | Classic Multi-AZ: **No**. Multi-AZ DB cluster: **Yes** | **Yes** (read-only) |
| **Can serve writes?** | Only the primary | **No** (only after promotion) |
| **Location** | Different **AZ**, same Region | Same Region **or different Region** |
| **Failover** | **Automatic** | **Manual** (promote the replica) |
| **Endpoint** | One endpoint (switches automatically) | **Separate endpoint** for each replica |
| **Analogy** | **Backup twin** that takes over if the main fails | **Extra reading counters** that share the load |

> **Remember:** *Multi-AZ = Safety. Read Replica = Speed.* You can (and often should) use **both** together.

---

## 🧪 11. Practical 2 — Enable Multi-AZ and Test Failover

### Enable Multi-AZ on an Existing Database

1. **RDS → Databases →** select your DB → **Modify**.
2. Under **Availability & durability** (or *Multi-AZ deployment*), choose **Create a standby instance (Multi-AZ)**.
3. Click **Continue**.
4. **Scheduling of modifications:** choose **Apply immediately** (for practice) → **Modify DB instance**.
5. The status changes to *Modifying*. AWS creates a standby copy in another AZ. Wait until it's **Available** again.
6. In the DB details, you will see **Secondary Zone** filled in.

*(You can also tick Multi-AZ at creation time under **Availability & durability**. It is not part of the free tier and costs about double, since you run two instances.)*

### Test Failover

1. Select the DB → **Actions → Reboot**.
2. Tick **Reboot with failover?** → **Confirm**.
3. Watch the **Events** tab (or **Logs & events**): you will see messages like *"Multi-AZ instance failover started / completed"*.
4. After 1–2 minutes, check the **Availability Zone** field. The **primary** and **secondary** zones are now **swapped** ✅.
5. Your **endpoint stays the same**. Your app reconnects without any change.

---

## 🧪 12. Practical 3 — Create and Use a Read Replica

> Prerequisite: **Automated backups must be enabled** on the source (retention period greater than 0) before you can create a read replica.

### Steps

1. **RDS → Databases →** select the source DB.
2. **Actions → Create read replica**.
3. Configure:
   - **DB instance identifier:** `my-rds-demo-replica`
   - **Destination Region:** same Region, or another Region (e.g., Singapore) for a cross-Region replica
   - **Instance class:** can be the same or different
   - **Public access:** Yes/No as required
   - **Security group:** allow 3306 as before
4. Click **Create read replica**. Wait until its status is **Available**.
5. Open the replica and copy **its own endpoint**.

### Test

1. Connect to the **primary** and insert a row:

```sql
USE demo;
INSERT INTO customers (name, city) VALUES ('Keto', 'Tokyo');
```

2. Connect to the **replica endpoint**:

```bash
docker run -it --rm mysql:8.0 mysql -h <replica-endpoint> -u admin -p
```

3. Run `SELECT * FROM demo.customers;`. The new row appears (after a short delay) ✅.
4. Try to write on the replica:

```sql
INSERT INTO demo.customers (name, city) VALUES ('Test', 'Test');
```

You get an error such as *"The MySQL server is running with the --read-only option"*, which shows that the replica is **read-only** ✅.

### Promote a Replica (Optional)

1. Select the replica → **Actions → Promote**.
2. It becomes a **standalone, writable** database and stops replicating. (This can't be undone.)

---

## 💾 13. Backups, Snapshots and Recovery

| Type | Details | Real-Life Example |
| :--- | :--- | :--- |
| **Automated backups** | **Daily backup + transaction logs**. Retention **1 to 35 days** (7 by default in the console). Allows **point-in-time recovery (PITR)**, so you can restore to any second within the retention period | An **auto-save + daily backup** on your laptop: you can go back to how things were at 2:35 PM yesterday |
| **Manual snapshots** | You take them yourself. **Stored indefinitely** until you delete them. Can be copied to another Region or shared with another account | A **manual photo** of the whole whiteboard, kept for as long as you want |

> ⚠️ **Important:** Restoring **always creates a NEW database instance** with a **new endpoint**. It never overwrites the existing one. You then point your application to the new endpoint.

### Practical 4 — Snapshot and Restore

**Take a manual snapshot**

1. **RDS → Databases →** select DB → **Actions → Take snapshot**.
2. **Snapshot name:** `my-rds-demo-snap1` → **Take snapshot**.
3. Check **RDS → Snapshots → Manual**. Wait until it's **Available**.

**Restore from a snapshot**

1. **RDS → Snapshots →** select the snapshot → **Actions → Restore snapshot**.
2. Give the new instance a name (e.g., `my-rds-restored`), choose the class and settings → **Restore DB instance**.
3. A new DB appears with its **own endpoint**, containing the data as it was at the snapshot time ✅.

**Point-in-time restore (automated backups)**

1. Select DB → **Actions → Restore to point in time**.
2. Choose **Latest restorable time** or **Custom date and time**.
3. Enter a new instance name → **Restore to point in time**.

**Copy a snapshot to another Region (for disaster recovery)**

**Snapshots → select → Actions → Copy snapshot →** choose the destination Region.

> **💡 Real-Life Example:**  
> Someone accidentally runs `DELETE FROM orders;` at 3:05 PM. The team restores the database to **3:04 PM** using point-in-time recovery, and only about a minute of data is lost instead of everything.

---

## 🔐 14. Security and Monitoring

### 14.1 Network Security: VPC and Security Groups

- RDS runs inside your **VPC** (a private network).
- A **DB subnet group** tells RDS which subnets (AZs) it can use.
- **Security groups** act as a firewall. Allow the DB port only from trusted sources.
- **Public access:** *No* for production (database reachable only inside the VPC), *Yes* only for testing.

```text
 Internet --X--> [ RDS in private subnet ]      (blocked)
 Internet ----> [ EC2 App (public subnet) ] ---3306---> [ RDS (private subnet) ]   ✅
```

> **💡 Real-Life Example:** The **bank vault (DB)** is inside the building. Customers talk to the **counter staff (app)**, and only the staff can go to the vault.

### 14.2 Encryption and IAM

| Area | Feature | Meaning |
| :--- | :--- | :--- |
| **Data at rest** | **KMS-based encryption** | Encrypts the DB storage, backups, snapshots and replicas. **Choose it at creation time.** (An unencrypted DB can only be encrypted by copying a snapshot with encryption on, and restoring it.) |
| **Data in transit** | **SSL/TLS** | Encrypts the connection between the app and database |
| **Access control** | **IAM** | Controls **who can manage** RDS (create/delete/modify) and optionally lets users log in with **IAM database authentication** instead of passwords |

### 14.3 Monitoring

| Tool | What It Gives You |
| :--- | :--- |
| **Amazon CloudWatch** | Standard metrics: CPU, memory (freeable), connections, storage, read/write IOPS, replica lag. Set alarms on them |
| **Enhanced Monitoring** | **OS-level metrics** (processes, memory, CPU per process) at up to 1-second granularity |
| **Performance Insights** | Dashboard to see **which SQL queries** use the most time/resources and what the DB is waiting on |

> **💡 Real-Life Example:**  
> CloudWatch is the **car's dashboard** (speed, fuel). Enhanced Monitoring is the **engine diagnostics**. Performance Insights is the **mechanic's report on exactly which part is slowing the car**.

---

## 📈 15. Scaling an RDS Database

| Type | How | Notes |
| :--- | :--- | :--- |
| **Vertical scaling** (scale up) | **Modify** the instance and choose a bigger **instance class** (e.g., `db.t3.micro` → `db.m5.large`) | Brief downtime (more with single-AZ). Can apply during a maintenance window or immediately |
| **Storage scaling** | Increase allocated storage, or enable **Storage autoscaling** | Storage can grow, **not shrink** |
| **Horizontal scaling** (scale out) | Add **read replicas** | Helps **read** traffic. Writes still go to one primary (Aurora can have up to 15 readers) |

### Practical 5 — Resize the Instance

1. **RDS → Databases →** select DB → **Modify**.
2. Change **DB instance class** (e.g., to a larger class) and/or **Allocated storage**. For **Storage autoscaling**, tick **Enable storage autoscaling** and set a maximum.
3. **Continue** → choose **Apply immediately** (or during the next maintenance window) → **Modify DB instance**.
4. The status goes *Modifying* → *Available*. The endpoint stays the same.

> **💡 Real-Life Example:**  
> For a big sale, an online store upgrades its database from a small to a large instance (vertical), and adds 3 read replicas so product browsing doesn't slow down order processing (horizontal).

---

## 🏢 16. Common Use Cases for RDS

| Use Case | Why RDS Fits | Real-Life Example |
| :--- | :--- | :--- |
| **Web applications** | Structured data with relationships | A blog, a college portal, a booking site |
| **E-commerce platforms** | Handles **inventory, customer data and order transactions** with consistency | Products, carts, orders and payments on a shopping site |
| **Business applications** | **ERP, CRM and financial applications** needing strong data integrity | Salary systems, invoices, customer management tools |
| **Mobile app backends** | Reliable structured storage behind APIs | Ride-booking or food-delivery apps |
| **Reporting/analytics (small)** | Read replicas for reports without slowing the main app | A weekly sales report run on a replica |

### When NOT to Use RDS (Know the Limits)

- Storing **images/videos/large files** → use **S3**.
- Very high-scale, **key-value/NoSQL** data with flexible structure → consider **DynamoDB**.
- Needing **OS-level access** or unsupported database software → run it on **EC2** (or RDS Custom).

---

## 💰 17. RDS Cost Notes (Simple View)

You mainly pay for:

- **DB instance hours** (class and engine; Multi-AZ costs about 2×)
- **Storage** (GB per month) and **provisioned IOPS** if used
- **Backup storage** beyond the free amount (equal to your DB size)
- **Data transfer** out (and cross-Region replication/replicas)
- **License costs** for Oracle / SQL Server (unless "bring your own license")

**Tips:** use the **Free tier** template for practice (eligibility rules and limits can change, so check the console's free tier note), stop/delete unused databases, pick the right instance size, and use read replicas only when needed.

---

## ✅ 18. Quick Revision Summary

| # | Point |
| :---: | :--- |
| 1 | **RDS** = managed relational database service. AWS handles backups, patching, monitoring, scaling. You handle schema, queries and app access. |
| 2 | **Engines:** Aurora (MySQL/PostgreSQL compatible), MySQL, MariaDB, PostgreSQL, Oracle, SQL Server, IBM Db2. |
| 3 | **Aurora:** up to 5x MySQL / 3x PostgreSQL performance, up to 128 TB autoscaling storage, 6 copies across 3 AZs, up to 15 read replicas (<10 ms lag), automatic failover. |
| 4 | **Benefits:** HA and fault tolerance, vertical and horizontal scaling, automated backups, read replicas, Multi-AZ for DR, cost-effective. |
| 5 | **Multi-AZ:** **synchronous** replication to a standby in another AZ, **automatic failover**, for **availability** (not for scaling). |
| 6 | **Read replicas:** **asynchronous**, **read-only**, same or different Region, for **read scaling**; manual promotion. |
| 7 | **Automated backups:** daily + logs, point-in-time recovery (1–35 days). **Manual snapshots** stay until deleted. Restore = **new instance, new endpoint**. |
| 8 | **Security:** VPC + security groups (port 3306 for MySQL), **KMS** encryption at rest, **SSL/TLS** in transit, **IAM** for access control. |
| 9 | **Monitoring:** CloudWatch, Enhanced Monitoring, Performance Insights. |
| 10 | **Practical flow:** Create RDS MySQL (free tier, `admin`, public access) → open 3306 → note endpoint → EC2 with Docker → run Node app with `DB_HOST`, `DB_USER`, `DB_PASSWORD` → test in browser. |
| 11 | **Production tip:** keep RDS **private** and allow port 3306 **only from the app's security group**. |
| 12 | **Delete** test databases when done (they bill hourly). |

---

## 🎯 19. Common Interview Questions

1. **What is Amazon RDS?** A managed relational database service where AWS handles setup, patching, backups, monitoring and scaling.
2. **Which database engines does RDS support?** Aurora (MySQL/PostgreSQL compatible), MySQL, MariaDB, PostgreSQL, Oracle, SQL Server and IBM Db2.
3. **Difference between RDS and installing MySQL on EC2?** RDS is managed (automated backups, patching, Multi-AZ, monitoring). On EC2 you manage everything yourself but get OS-level control.
4. **Multi-AZ vs Read Replica?** Multi-AZ gives high availability using synchronous replication and automatic failover. Read replicas give read scalability using asynchronous replication and have separate endpoints.
5. **Does a Multi-AZ standby serve read traffic?** In classic Multi-AZ, no. In a Multi-AZ DB cluster (and Aurora), the readers can serve reads.
6. **Can a read replica be in another Region?** Yes (cross-Region read replica), useful for DR and for users in other Regions.
7. **How does failover work in Multi-AZ?** RDS detects failure and switches the DNS endpoint to the standby. No application change is needed.
8. **What happens when you restore from a snapshot?** A new DB instance with a new endpoint is created.
9. **How do you secure an RDS database?** Keep it in a private subnet, restrict security groups, enable KMS encryption and SSL/TLS, and use IAM and strong passwords.
10. **How can you scale RDS?** Vertically by changing the instance class, and horizontally by adding read replicas (plus storage autoscaling).
11. **What makes Aurora different?** Cloud-native storage with 6 copies across 3 AZs, faster performance, up to 15 low-lag replicas, auto-growing storage up to 128 TB and fast failover.
12. **Can you SSH into an RDS instance?** No. You connect using the database endpoint and port.
13. **What is the default MySQL port?** 3306 (PostgreSQL: 5432).
14. **Can you encrypt an existing unencrypted RDS DB?** Not directly. Take a snapshot, copy it with encryption enabled, and restore from the encrypted copy.
