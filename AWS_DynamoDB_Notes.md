# AWS DynamoDB — Notes
 
---
 
## 🧠 1. What is NoSQL?
 
> **NoSQL** is a type of database designed to **store and manage data in flexible, non-tabular formats**, which makes it ideal for handling **large volumes of unstructured data**.
 
In a relational (SQL) database like RDS, data must fit into **fixed tables with fixed columns**. In NoSQL, each record can have its **own shape**.
 
> **💡 Real-Life Example:**  
> - **SQL** = a **printed form** where every person must fill the same boxes (name, age, city).  
> - **NoSQL** = a **notebook** where you write whatever is needed for each person. One page may have a hobby list, another may have nothing but a phone number.
 
### Example of a Flexible "Document" (JSON)
 
```json
{
  "_id": 1,
  "name": "Raju",
  "email": "raju@example.com",
  "age": 35,
  "address": {
    "street": "123 Bollywood Blvd",
    "city": "Mumbai",
    "zip": "400001"
  },
  "hobbies": ["acting", "reading"]
}
```
 
Notice that this one record contains a **nested object** (`address`) and a **list** (`hobbies`). In a relational database, this would normally need 2-3 separate tables. In a document database, it stays together in **one item**.
 
### Types of NoSQL Databases (Good to Know)
 
| Type | Stores Data As | Example |
| :--- | :--- | :--- |
| **Key-value** | Key → value | DynamoDB, Redis |
| **Document** | JSON-like documents | DynamoDB, MongoDB |
| **Column-family** | Wide columns | Cassandra |
| **Graph** | Nodes and relationships | Neptune |
 
---
 
## ⚡ 2. What is Amazon DynamoDB?
 
> **Amazon DynamoDB: a fast and flexible NoSQL database service for any scale.**
>
> DynamoDB is a **fully managed, key-value and document database** that delivers **single-digit-millisecond performance at any scale**.
 
- **Fully managed:** AWS runs the servers, storage, patching, replication and backups.
- **Key-value and document:** you store items by key, and each item can be a JSON-like document.
- **Single-digit millisecond speed:** responses in a few milliseconds, whether you have 100 records or 100 billion.
 
> **💡 Real-Life Example:**  
> Think of DynamoDB as a **giant, super-fast cloak room at a stadium**. You hand over your bag (item) and get a **token number** (key). When you come back with the token, the attendant finds your bag **instantly**, even if there are a million bags. The cloak room also **expands by itself** when the crowd grows.
 
### How DynamoDB Stores Data
 
> DynamoDB stores data as **items** in **tables**, with each item represented as a **JSON-like document** consisting of **key-value pairs**.
 
```text
   table: users
   +--------------------------------------------------------------+
   |   [ item ]            [ item ]            [ item ]           |
   |   name: Raju          name: Sham          name: Baburao      |
   |   age: 25             age: 28             age: 45            |
   +--------------------------------------------------------------+
        (documents)  Each item = one document with attributes (key-value pairs)
```
 
---
 
## 🧱 3. Core Concepts (SQL vs DynamoDB Words)
 
| DynamoDB Term | Meaning | SQL Equivalent | Example |
| :--- | :--- | :--- | :--- |
| **Table** | A collection of items | Table | `users`, `Contacts` |
| **Item** | One record/document | Row | `{name: Raju, age: 25}` |
| **Attribute** | A single key-value field inside an item | Column | `name`, `age` |
| **Primary key** | Uniquely identifies each item (**required**) | Primary key | `id` |
 
### Primary Key Types
 
| Type | Made Of | Example |
| :--- | :--- | :--- |
| **Simple primary key** | **Partition key** only | `id` |
| **Composite primary key** | **Partition key + Sort key** | `customer_id` (partition) + `order_date` (sort) |
 
- **Partition key:** DynamoDB runs it through a hash function to decide **where (which partition) the item is stored**. Items with different partition keys are spread across many servers, which is how DynamoDB scales.
- **Sort key:** keeps items with the same partition key **ordered**, so you can fetch ranges (e.g., "all orders of customer 101 in December").
 
> **Only the primary key is mandatory.** All other attributes are flexible, and every item can have different ones.
 
### Limits to Remember
 
- **Maximum item size:** 400 KB.
- Data types: String, Number, Binary, Boolean, Null, List, Map, and Sets.
- You usually **query by key** (very fast). It is not designed for complex joins like SQL.
 
---
 
## 🆚 4. DynamoDB vs RDS (SQL vs NoSQL)
 
| Feature | **RDS (Relational / SQL)** | **DynamoDB (NoSQL)** |
| :--- | :--- | :--- |
| **Data model** | Tables, rows, columns (fixed schema) | Tables of items (flexible schema) |
| **Query language** | SQL (joins, complex queries) | API / PartiQL, mainly by key |
| **Scaling** | Mostly vertical (+ read replicas) | **Automatic horizontal scaling** |
| **Servers** | You choose an instance size | **Serverless**: no instances to manage |
| **Performance** | Depends on instance size and query design | Consistent **single-digit millisecond** |
| **Best for** | Complex relationships and transactions (ERP, banking) | Huge scale, simple access patterns (games, IoT, carts) |
| **Connect using** | Endpoint + port + username/password | AWS API using **IAM credentials/roles** |
| **Analogy** | **Excel with linked sheets** | **A very fast key-based lookup locker** |
 
> **Rule of thumb:** Need joins and complex reports → **RDS**. Need massive scale and ultra-fast simple lookups → **DynamoDB**.
 
---
 
## 🏢 5. Who Uses DynamoDB? Use Cases
 
The course slides show companies like **Dropbox, Snap Inc. and Zoom** as DynamoDB users, because it handles huge numbers of users and requests reliably.
 
> DynamoDB's **flexible data model** and **reliable performance** make it a great fit for **mobile, web, gaming, advertising technology, Internet of Things (IoT)** and other applications.
 
| Use Case | Why DynamoDB Fits | Real-Life Example |
| :--- | :--- | :--- |
| **Mobile apps** | Millions of users, fast profile/session lookups | A food-delivery app saving user sessions and preferences |
| **Web apps** | Auto-scaling during traffic spikes | An e-commerce **shopping cart** during a sale |
| **Gaming** | Real-time leaderboards, player profiles, game state | A multiplayer game storing scores and inventory |
| **Ad tech** | Very high read/write rates with tiny latency | Real-time ad bidding and user targeting |
| **IoT** | Millions of sensor readings per second | Smart meters/vehicles sending data every few seconds |
| **Session/metadata stores** | Simple key lookups at scale | Login sessions for a large website |
 
---
 
## ⭐ 6. Key Benefits of DynamoDB
 
| Benefit | What It Means | Real-Life Example |
| :--- | :--- | :--- |
| **Serverless** | **No server provisioning, software installation, maintenance or patching** | Using electricity from the grid instead of owning a generator |
| **Automatic scaling** | **Instantly scales up or down** with demand, with no manual adjustments | A rubber band stretching to fit however many papers you put in |
| **Zero downtime** | **Continuous availability without maintenance windows** | A 24×7 pharmacy that never closes for cleaning |
| **On-demand pricing** | **Pay only for the read/write requests** you use. Ideal for fluctuating workloads | A **prepaid taxi meter**: you pay per ride, not for owning a car |
| **Idle cost savings** | In on-demand mode, **no request charges when there's no traffic** | Switching off the lights when a room is empty |
 
> ⚠️ **Fine print:** Even if no one uses your table, you still pay a small amount for the **data stored**. Also, in **provisioned** mode you pay for the capacity you reserve, even if it is idle.
 
### Built-in Reliability
 
- Data is automatically **replicated across multiple Availability Zones** in a Region.
- **Encryption at rest** is on by default.
- **Backups:** on-demand backups and **point-in-time recovery (PITR)**.
 
---
 
## 💰 7. Capacity Modes, Pricing and Free Tier
 
### Read/Write Capacity Units
 
| Unit | Meaning |
| :--- | :--- |
| **RCU** (Read Capacity Unit) | One **strongly consistent** read per second of an item up to **4 KB** (or two eventually consistent reads) |
| **WCU** (Write Capacity Unit) | One write per second of an item up to **1 KB** |
 
### Two Capacity Modes
 
| Mode | How It Works | Best For | Analogy |
| :--- | :--- | :--- | :--- |
| **On-demand** | No planning. You pay **per request**. Scales instantly | New apps, unpredictable or spiky traffic | **Pay-per-ride taxi** |
| **Provisioned** | You set **RCU/WCU** (can use **auto scaling**). Cheaper if traffic is steady and predictable | Steady, known workloads | **Monthly bus pass** |
 
### Free Tier
 
> DynamoDB offers a **free tier** that provides **25 GB of storage**. The free tier also includes **25 provisioned Write/Read Capacity Units (WCU, RCU)**, which is enough to handle about **200 million requests per month**.
 
*(Free tier rules can change over time. Check the current AWS pricing page and the console's free tier notice before relying on this.)*
 
---
 
## 🧪 8. Practical 1 — Create a DynamoDB Table and Add Items
 
### Steps
 
1. Go to **AWS Console → DynamoDB → Tables → Create table**.
2. **Table name:** `Contacts`
3. **Partition key:** `id` and **Type:** `String`
4. **Sort key:** leave empty.
5. **Table settings:** *Default settings* (or *Customize settings* to select **On-demand** capacity mode).
6. Click **Create table**. Wait until the status is **Active** (a few seconds).
 
### Add Items Manually
 
1. Open the `Contacts` table → **Explore table items → Create item**.
2. Switch to **JSON view** (toggle at top right) and paste:
 
```json
{
  "id": { "S": "1" },
  "name": { "S": "Raju" },
  "phone": { "S": "9876543210" },
  "city": { "S": "Mumbai" }
}
```
 
*(In the DynamoDB JSON format, `S` = String, `N` = Number, `BOOL` = Boolean, `L` = List, `M` = Map.)*
 
3. Click **Create item**.
4. Create another item with **different attributes** to see the flexible schema:
 
```json
{
  "id": { "S": "2" },
  "name": { "S": "Sham" },
  "email": { "S": "sham@example.com" },
  "hobbies": { "L": [ { "S": "cricket" }, { "S": "music" } ] }
}
```
 
Both items live in the same table even though they have different attributes ✅.
 
### Read Data: Scan vs Query
 
- **Scan:** reads **every item** in the table (slow and costly for big tables). In **Explore table items**, choose **Scan** → **Run**.
- **Query:** finds items **by partition key** (fast and cheap). Choose **Query**, enter `id = 1` → **Run**.
 
| | Query | Scan |
| :--- | :--- | :--- |
| **How** | Uses the key to jump straight to the data | Reads the whole table |
| **Speed/Cost** | Fast, cheap | Slow, expensive on large tables |
| **Analogy** | Looking up a word using the dictionary index | Reading the whole dictionary page by page |
 
### (Optional) Same Thing with AWS CLI
 
```bash
aws dynamodb put-item --table-name Contacts \
  --item '{"id":{"S":"3"},"name":{"S":"Baburao"},"age":{"N":"45"}}'
 
aws dynamodb get-item --table-name Contacts \
  --key '{"id":{"S":"3"}}'
```
 
---
 
## 🐳 9. Practical 2 — Docker-Based Node.js App with DynamoDB (EC2)
 
### Architecture
 
```text
   Browser ---HTTP :80---> [ EC2 instance ]  ----- AWS API (HTTPS) -----> [ DynamoDB ]
                           [ Docker:        ]       using IAM access keys    table: Contacts
                           [ Node.js app    ]
```
 
Unlike RDS, there is **no hostname/port/password**. The app talks to DynamoDB through the **AWS API**, so it needs **AWS credentials** (IAM) and the **Region**.
 
### Step A — Create the DynamoDB table
 
As in Practical 1: table **`Contacts`**, partition key **`id`** (**String**). Make sure you create it in the **same Region** you pass to the app.
 
### Step B — Create IAM Access Keys for the App
 
1. Go to **IAM → Users → Create user** (e.g., `dynamodb-app-user`).
2. **Set permissions → Attach policies directly →** choose **`AmazonDynamoDBFullAccess`** (fine for practice).
3. **Create user**. Open the user → **Security credentials → Create access key**.
4. Use case: **Application running on an AWS compute service** or **Other** → **Next → Create access key**.
5. **Copy the Access key ID and Secret access key** (the secret is shown only once).
 
> ⚠️ **Security warnings:**
> - **Never** put access keys in code, GitHub, screenshots or chat messages.
> - In real projects, **don't use access keys on EC2 at all**. Attach an **IAM Role** to the EC2 instance with a minimal DynamoDB policy, and the AWS SDK picks up credentials automatically. (If the demo app doesn't pick up the role, use keys only for practice.)
> - Delete the access keys and the IAM user after the practical.
 
### Step C — Launch EC2 and Install Docker
 
1. Launch an EC2 instance (Amazon Linux, `t2.micro`/`t3.micro`). Security group: allow **SSH (22)** and **HTTP (80)**.
2. Connect and run:
 
```bash
sudo yum install -y docker
sudo service docker start
sudo usermod -aG docker ec2-user
sudo docker pull philippaul/node-dynamodb-demo
```
 
| Command | What It Does |
| :--- | :--- |
| `sudo yum install -y docker` | Installs Docker |
| `sudo service docker start` | Starts Docker |
| `sudo usermod -aG docker ec2-user` | Lets `ec2-user` use Docker without `sudo` (after logging out and in) |
| `sudo docker pull philippaul/node-dynamodb-demo` | Downloads the demo Node.js app image |
 
### Step D — Run the App Container
 
```bash
docker run --rm -d -p 80:3000 --name node-dynamo-app \
  -e AWS_REGION=your-region \
  -e AWS_ACCESS_KEY_ID=your-access-key \
  -e AWS_SECRET_ACCESS_KEY=your-secret-key \
  philippaul/node-dynamodb-demo
```
 
| Option | Meaning |
| :--- | :--- |
| `--rm` | Delete the container when it stops |
| `-d` | Run in the background |
| `-p 80:3000` | EC2 **port 80** → container **port 3000** (where the Node app listens) |
| `--name node-dynamo-app` | Give the container a friendly name |
| `-e AWS_REGION=...` | Region of your table, e.g., `ap-south-1` |
| `-e AWS_ACCESS_KEY_ID=...` | The IAM user's access key |
| `-e AWS_SECRET_ACCESS_KEY=...` | The IAM user's secret key |
 
If you get a "permission denied" error for Docker, put `sudo` before `docker`, or log out and back in.
 
### Step E — Test
 
1. Open `http://<EC2-public-ip>` in the browser.
2. Use the app to **add a contact** (name, phone, etc.).
3. Go to **DynamoDB → Tables → Contacts → Explore table items → Run**. Your new item appears ✅.
4. If the page doesn't load: `docker ps` (is it running?) and `docker logs node-dynamo-app` (check errors such as wrong Region or missing permissions).
 
### Step F — Clean Up
 
1. `docker stop node-dynamo-app`, then **terminate the EC2 instance**.
2. **Delete the DynamoDB table** (Tables → select → Delete).
3. **Delete the access keys / IAM user.**
 
---
 
## 🔧 10. Other Important DynamoDB Features (Quick Reference)
 
| Feature | What It Does | Real-Life Example |
| :--- | :--- | :--- |
| **Eventually vs strongly consistent reads** | *Eventually consistent* (default) may briefly show old data but is cheaper. *Strongly consistent* always returns the latest | Checking a bank balance **instantly** vs seeing yesterday's passbook |
| **Secondary indexes (GSI / LSI)** | Let you query by **other attributes** than the primary key | An extra index at the back of a book |
| **DynamoDB Streams** | A log of item changes that can trigger **Lambda** | A CCTV log that rings an alarm when something changes |
| **TTL (Time to Live)** | Automatically deletes items after a time you set | Self-destructing messages, expiring login sessions |
| **Backups and PITR** | On-demand backups and restore to any second in the last 35 days | Time machine for your table |
| **Transactions** | All-or-nothing writes across multiple items | Transferring money: debit and credit both succeed or both fail |
| **Encryption** | At rest by default (KMS), in transit via HTTPS | Locked cabinet + sealed envelope |
| **IAM access control** | Control who can read/write which tables/items | Staff badges with different access levels |
 
---
 
## 🚀 11. DynamoDB Accelerator (DAX)
 
> **DAX** is a **fully managed, in-memory cache for DynamoDB**.
> - Offers **microsecond latency**, up to **10x performance** over standard DynamoDB queries.
> - **High availability and scalability:** can be deployed in **multiple AZs**.
> - DAX is **only for DynamoDB** and integrated with it, while **ElastiCache** can be used for **other databases**.
 
> **💡 Real-Life Example:**  
> A popular **tea stall** keeps frequently ordered cups **ready on the counter** (DAX cache) instead of brewing from scratch (DynamoDB) each time. Regular orders are served almost instantly, and the kitchen isn't overloaded.
 
### Architecture (from the slide)
 
```text
 +------------------------------ Amazon VPC ------------------------------+
 |                                                                         |
 |   [ EC2 instance ]            [ DAX Cluster ]                           |      [ Amazon
 |   [ Your App     ] <------->  [ cache nodes ] <-------------------------+---->  DynamoDB ]
 |   [ + DAX client ]            (multi-AZ)                                |
 +-------------------------------------------------------------------------+
```
 
### How It Works
 
1. Your app uses the **DAX client** (a drop-in replacement for the DynamoDB SDK client) and talks to the **DAX cluster endpoint**.
2. **Cache hit:** DAX returns the data from memory in **microseconds**.
3. **Cache miss:** DAX fetches the data from DynamoDB, stores it in cache, and returns it.
4. Writes go through DAX to DynamoDB (**write-through cache**).
 
### When to Use DAX
 
- ✅ **Read-heavy** workloads reading the **same items repeatedly** (product pages, leaderboards, trending content)
- ✅ Need **microsecond** response times
- ❌ Not helpful for **write-heavy** workloads or when you need **strongly consistent** reads every time (those bypass the cache)
 
### DAX vs ElastiCache
 
| | **DAX** | **ElastiCache** |
| :--- | :--- | :--- |
| **Works with** | **DynamoDB only** | **Other databases** (RDS, etc.) and general caching |
| **Integration** | Built-in, nearly no code changes | You write the caching logic |
 
---
 
## 🧪 12. Practical 3 — Create a DAX Cluster (Overview)
 
> ⚠️ DAX is **not part of the free tier** and costs money per node-hour. Create it only to learn, then delete it immediately.
 
### Steps
 
1. Go to **DynamoDB → DAX → Clusters → Create cluster**.
2. **Cluster name:** `my-dax-cluster`.
3. **Node type:** a small one (e.g., `dax.t3.small`).
4. **Cluster size:** 3 nodes for production (multi-AZ high availability). For learning, 1 node is cheapest.
5. **Subnet group:** create one containing subnets of your VPC (select multiple AZs).
6. **Security group:** allow inbound **TCP 8111** (DAX port; 9111 for encrypted) **from your EC2 app's security group**.
7. **IAM role:** let DAX create one, with access to your DynamoDB table(s).
8. **Create cluster**, wait until it's **Available**, and copy the **cluster endpoint**.
9. In your application, use the **DAX client library** and connect to that endpoint instead of the normal DynamoDB endpoint.
10. **Clean up:** delete the DAX cluster after testing.
 
---
 
## 🌍 13. DynamoDB Global Tables
 
> **Global Tables** automatically **replicate your DynamoDB table across multiple AWS Regions**, so a worldwide app can read and write data **close to its users**.
 
```text
                    Globally dispersed users
                              |
                         [ Global App ]
          +-------------------+-------------------+
          |                   |                   |
   Replica (N. America) <-> Replica (Europe) <-> Replica (Asia)
        [ table ]            [ table ]            [ table ]
              <========= automatic two-way replication =========>
```
 
### Key Points
 
- **Multi-Region, multi-active:** every replica can accept **reads and writes**. Changes are copied to all other Regions automatically.
- **Low latency worldwide:** each user connects to the **nearest Region**.
- **Disaster recovery:** if one Region has an outage, the app can use another Region's replica.
- Replication is **asynchronous** (usually within about a second). If the same item is updated in two Regions at the same time, **the most recent write wins**.
- No extra code is needed. You just add Regions to the table.
 
> **💡 Real-Life Example:**  
> A global **online game** stores player profiles in DynamoDB Global Tables with replicas in the US, Europe and Asia. A player in Mumbai talks to the **Asia replica** (fast), a player in London talks to the **Europe replica** (fast), and both see the same player data in near real time. If the Asia Region goes down, those players can be served from another Region.
 
---
 
## 🧪 14. Practical 4 — Create a Global Table (Add a Replica Region)
 
### Steps
 
1. Open **DynamoDB → Tables →** select your table (e.g., `Contacts`).
2. Go to the **Global tables** tab → **Create replica**.
3. Choose the **replication Region** (e.g., *Asia Pacific (Singapore)*) → **Create replica**.
4. Wait until the replica's status is **Active** (a few minutes). DynamoDB Streams are used under the hood, and AWS enables what is needed.
5. **Test replication:**
   - In the original Region (Mumbai), **add an item** to `Contacts`.
   - Switch the Console Region (top right) to **Singapore** → DynamoDB → Tables → `Contacts` → **Explore table items**.
   - The new item **appears there** ✅.
   - Now **add an item in Singapore** and check that it shows up in Mumbai ✅ (two-way replication).
6. **Clean up:** delete the replica from the **Global tables** tab first, then delete the table(s).
 
> **Note:** Replicas increase cost, because you pay for storage and replicated writes in **each** Region.
 
---
 
## ✅ 15. Quick Revision Summary
 
| # | Point |
| :---: | :--- |
| 1 | **NoSQL** = flexible, non-tabular data model for large amounts of unstructured data. |
| 2 | **DynamoDB** = fully managed **key-value + document** NoSQL database with **single-digit millisecond** speed at any scale. |
| 3 | Data is stored as **items** (JSON-like documents with key-value pairs) inside **tables**. |
| 4 | **Primary key** is mandatory: partition key, or partition + sort key. Other attributes are flexible. Max item size is 400 KB. |
| 5 | Used by Dropbox, Snap and Zoom. Great for mobile, web, gaming, ad-tech and IoT. |
| 6 | **Benefits:** serverless, automatic scaling, zero downtime, on-demand pricing, no cost for requests when idle. |
| 7 | **Capacity modes:** On-demand (pay per request) vs Provisioned (RCU/WCU). Free tier: 25 GB + 25 RCU/WCU (about 200 M requests/month). |
| 8 | **Practical:** create table `Contacts` (pk `id`, String) → EC2 + Docker + IAM keys → run `philippaul/node-dynamodb-demo` with `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`. |
| 9 | Connect to DynamoDB with **IAM credentials over the AWS API** (no DB endpoint/password like RDS). Prefer **IAM roles** over access keys. |
| 10 | **Query** (by key) is fast. **Scan** (whole table) is slow and costly. |
| 11 | **DAX** = in-memory cache for DynamoDB, **microsecond** latency, up to **10x** faster, multi-AZ. **Only for DynamoDB** (ElastiCache is for other DBs). |
| 12 | **Global Tables** = multi-Region, multi-active replication for low latency worldwide and disaster recovery. |
| 13 | Delete test tables, DAX clusters, replicas and IAM keys after practice. |
 
---
 
## 🎯 16. Common Interview Questions
 
1. **What is DynamoDB?** A fully managed, serverless NoSQL (key-value and document) database that gives single-digit-millisecond performance at any scale.
2. **How is DynamoDB different from RDS?** RDS is relational (SQL, joins, fixed schema, instances you size). DynamoDB is NoSQL (flexible schema, key-based access, serverless, automatic horizontal scaling).
3. **What is a partition key and a sort key?** The partition key decides where an item is stored. The sort key orders items sharing the same partition key. Together they form a composite primary key.
4. **What are RCU and WCU?** Read and Write Capacity Units used in provisioned mode to define throughput.
5. **On-demand vs provisioned mode?** On-demand = pay per request, no planning, for unpredictable traffic. Provisioned = reserve RCU/WCU, cheaper for steady traffic.
6. **Query vs Scan?** Query uses the key and is efficient. Scan reads the entire table.
7. **What is DAX?** An in-memory cache for DynamoDB offering microsecond latency, useful for read-heavy workloads.
8. **DAX vs ElastiCache?** DAX is only for DynamoDB and is integrated with it. ElastiCache can be used with other databases and general caching.
9. **What are Global Tables?** Multi-Region, multi-active replicated tables for low-latency global access and disaster recovery.
10. **How does an application connect to DynamoDB?** Through the AWS SDK/API using IAM credentials (best: an IAM role attached to the EC2/Lambda), not through a username and password.
11. **Is data in DynamoDB highly available?** Yes. It is automatically replicated across multiple AZs, and Global Tables add multi-Region replication.
12. **What is the maximum item size?** 400 KB.
13. **When would you NOT use DynamoDB?** For complex joins, ad-hoc analytical SQL queries, or applications requiring a rigid relational model. Use RDS or Redshift instead.
 
