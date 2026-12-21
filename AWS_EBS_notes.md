# AWS EBS — Revision Notes
 
---
 
## 💾 1. What is AWS EBS?
 
**AWS EBS (Elastic Block Store)** is a cloud storage service that gives EC2 instances **durable, high-performance block storage**. It works like a **virtual hard drive** that you plug into your EC2 instance.
 
The most important point: the data on an EBS volume **stays safe even when the EC2 instance is stopped, restarted, or terminated** (if you keep the volume, see Section 6).
 
> **💡 Real-Life Example:**  
> Think of EC2 as your laptop and EBS as an **external hard drive / pen drive**. If your laptop breaks, you can unplug the hard drive and connect it to another laptop. Your files are still there. EBS lets you do exactly this with servers.
 
### Why is "Block" Storage Used?
 
Block storage divides data into fixed-size blocks, which makes it very fast for frequent reads and writes. Operating systems and databases love this.
 
| Storage Type | AWS Service | Real-Life Analogy | Best For |
| :--- | :--- | :--- | :--- |
| **Block** | EBS | Your laptop's hard disk / SSD | OS, databases, apps |
| **Object** | S3 | Google Drive / Dropbox | Photos, videos, backups |
| **File** | EFS | Shared office network drive | Many servers sharing files |
 
---
 
## 🔌 2. How EBS and EC2 Work Together
 
### 2.1 Attach one EBS to one EC2
 
```text
        +-----------+
        |    EBS    |   (virtual hard drive)
        +-----+-----+
              |
              | attached
              |
        +-----+-----+          +-----------+
        |    ec1    |          |    ec2    |
        +-----------+          +-----------+
```
 
### 2.2 If the EC2 is terminated, the EBS can be reused
 
If `ec1` is terminated, we can attach the same EBS volume to `ec2`. The data is still there.
 
```text
        +-----------+
        |    EBS    |
        +-----+-----+
              |
              |  re-attached
              |
 +-----------+      +-----------+
 |    ec1    |      |    ec2    |
 | TERMINATED|      |  running  |
 +-----------+      +-----------+
```
 
> **💡 Real-Life Example:**  
> Your office laptop crashes. IT takes out the hard disk and puts it in a new laptop. You continue working with all your files. 
 
### 2.3 One EC2 can have many EBS volumes
 
An EC2 instance can have **multiple EBS volumes** attached (for example, one for the OS and one for data).
 
```text
    +--------+        +--------+
    |  EBS1  |        |  EBS2  |
    +---+----+        +----+---+
        \                 /
         \               /
          +------+------+
          |     ec2     |
          +-------------+
```
 
> **💡 Real-Life Example:**  
> Your PC has a **C: drive** for Windows and a **D: drive** for your personal data. Both are connected to the same computer.
 
### Rule of Thumb
 
| Question | Answer |
| :--- | :--- |
| Can one EC2 use many EBS volumes? | ✅ Yes |
| Can one EBS be attached to many EC2 at the same time? | ❌ Normally **No** (only `io1`/`io2` support *Multi-Attach*, with limits) |
| Can an EBS be moved to another EC2? | ✅ Yes, detach and attach again (in the **same AZ**) |
 
---
 
## 🗄️ 3. Use Case — Database Hosting
 
If you host a **MySQL or PostgreSQL** database on EC2, you need storage that is **fast, reliable and persistent**, because the database is reading and writing all the time.
 
EBS gives you:
 
- ⚡ **Speed** for frequent read/write operations
- 💾 **Persistence** that survives stop and restart of the EC2 instance
- 📸 **Backups** using snapshots
 
> **💡 Real-Life Example:**  
> An online shopping app stores customer orders in MySQL. If the server restarts at 2 AM, no orders should disappear. The database files live on EBS, so after the restart everything is still there.
 
---
 
## ⭐ 4. Important Points About EBS
 
### 4.1 Region and AZ Specific
 
An EBS volume lives in **one Availability Zone (AZ)** of one Region. It can only be attached to an EC2 instance **in the same AZ**.
 
```text
                 Mumbai Region (ap-south-1)
 
   +----------------+  +----------------+  +----------------+
   |   AZ: 1a       |  |   AZ: 1b       |  |   AZ: 1c       |
   |                |  |                |  |                |
   |  [EBS2]        |  |                |  |                |
   |  [EC2 ✅ can   |  |  [EC2 ❌ cannot|  |  [EC2 ❌ cannot|
   |   attach]      |  |   attach]      |  |   attach]      |
   +----------------+  +----------------+  +----------------+
```
 
> **💡 Real-Life Example:**  
> Your pen drive is in your Delhi office. You cannot plug it into a computer in the Mumbai office without physically carrying it there. To use the data in Mumbai, you must first copy it (this is what **snapshots** do, see Section 7).
 
### 4.2 Built-in Redundancy
 
EBS volumes are **automatically replicated within the same AZ**. If one piece of hardware fails, your data is not lost.
 
> **💡 Real-Life Example:**  
> Like a bank that keeps multiple copies of your account records in the same building, so one broken computer does not erase your balance.
 
*(Note: this protects you from hardware failure, not from a whole AZ going down. For that, take snapshots.)*
 
### 4.3 Different Volume Types
 
`gp2/gp3`, `io1/io2`, `st1`, `sc1` (details in Section 5).
 
### 4.4 Encryption and Snapshots
 
- **Encryption:** You can encrypt EBS volumes (using AWS KMS) so that data is unreadable without the key.
- **Snapshots:** You can take backups of a volume.
 
> **💡 Real-Life Example:**  
> Encryption is like putting a lock on your hard drive. Even if someone steals it, they cannot read your files without the key.
 
### 4.5 Scalable (Resizable)
 
- You can **increase the size** of a volume whenever you need.
- **No data loss** happens while resizing.
- **No need to restart** the EC2 instance.
 
> **💡 Real-Life Example:**  
> Like your phone storage becoming full, and instantly getting more space without losing any photos or restarting the phone.
 
*(Note: you can increase size, but you cannot decrease it.)*
 
---
 
## 🧱 5. Types of EBS Volumes
 
| Type | Name | Best For | Real-Life Example | Analogy |
| :--- | :--- | :--- | :--- | :--- |
| **gp2 / gp3** | General Purpose SSD | Balance of price and performance. Boot volumes, small/medium databases, dev/test | A company website, a blog, a test server | Regular family car |
| **io1 / io2** | Provisioned IOPS SSD | I/O-intensive, critical workloads (databases) | Banking app, large production MySQL/Oracle DB | Sports car built for speed |
| **st1** | Throughput Optimized HDD | Big data, log processing, large sequential data | Processing millions of server log lines every day | Cargo truck that carries heavy loads steadily |
| **sc1** | Cold HDD | Rarely accessed data, lowest cost | Old records kept for compliance, accessed once a year | Warehouse storage for old files |
 
### Quick Decision Guide
 
```text
 Need a boot disk / general use?  ----------->  gp3  (default choice)
 Need very high, steady IOPS (DB)? ---------->  io2
 Large data, read in big chunks (logs)? ----->  st1
 Rarely used, cheapest? --------------------->  sc1
```
 
### Extra Points
 
- **SSD vs HDD:** SSD types (`gp`, `io`) are good for random, frequent reads/writes. HDD types (`st1`, `sc1`) are cheaper and good for large sequential data.
- `st1` and `sc1` **cannot be used as a boot volume**.
- **gp3** is newer than gp2 and usually cheaper, and you can set IOPS and throughput separately.
- **IOPS** = how many read/write operations per second the disk can do.
 
---
 
## 🗑️ 6. Delete on Termination
 
When you terminate an EC2 instance, what happens to its EBS volumes? This is controlled by the **"Delete on termination"** setting.
 
| Volume | Default Value | What Happens When EC2 Is Terminated |
| :--- | :---: | :--- |
| **Root volume** (the OS disk) | ✅ Enabled | Volume is **deleted** |
| **Additional volume** you attach | ❌ Disabled | Volume is **kept** (data stays safe) |
 
You can change this setting for any volume.
 
> **💡 Real-Life Example:**  
> Think of a hotel room. When you check out (terminate), the hotel clears the room (root volume deleted). But the suitcase you kept in the locker (extra volume) is still there for you to collect.
 
> ⚠️ **Tip:** If your database is on a separate volume, keep "Delete on termination" **disabled** so a wrong click on "Terminate" does not erase your data. If you only want to test something, enable it so you are not charged for forgotten volumes.
 
---
 
## 🧪 7. Practical 1 — Create an EBS Volume and Attach it to an EC2 Instance
 
### What We Will Do
 
```text
 [1] Launch EC2   -->   [2] Create EBS (same AZ)   -->   [3] Attach
                                                              |
 [6] Test data   <--   [5] Mount it   <--   [4] Format it  <--+
```
 
### Step A — Launch an EC2 instance and note its AZ
 
1. Go to **AWS Console → EC2 → Instances → Launch instance**.
2. Choose a name (e.g., `ebs-demo`), an Amazon Linux AMI, instance type `t2.micro`/`t3.micro`, and a key pair.
3. Launch the instance.
4. Open the instance and note its **Availability Zone** (e.g., `ap-south-1a`) in the *Networking/Details* tab.
 
### Step B — Create the EBS volume
 
1. In the left menu, go to **EC2 → Elastic Block Store → Volumes**.
2. Click **Create volume**.
3. Fill in:
   - **Volume type:** `gp3`
   - **Size:** `5` GiB (small for practice)
   - **Availability Zone:** the **same AZ as your instance** (e.g., `ap-south-1a`) ⚠️
   - **Encryption:** optional (enable it if you want to practice)
   - **Tags:** `Name = my-data-volume`
4. Click **Create volume** and wait until the state is **Available**.
 
### Step C — Attach the volume to the EC2 instance
 
1. Select the new volume → **Actions → Attach volume**.
2. Choose your EC2 instance.
3. Keep the device name suggested (e.g., `/dev/sdf`).
4. Click **Attach volume**. The state changes to **In-use**.
 
> If your instance does not appear in the list, the AZ is different. Delete the volume and create it again in the correct AZ.
 
### Step D — Connect to the instance and check the disk
 
Connect with **EC2 Instance Connect** or SSH, then run:
 
```bash
lsblk
```
 
Example output:
 
```text
NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
nvme0n1       259:0    0   8G  0 disk
└─nvme0n1p1   259:1    0   8G  0 part /
nvme1n1       259:2    0   5G  0 disk              <-- our new EBS (no mountpoint yet)
```
 
> The new disk may be named `xvdf` or `nvme1n1` depending on the instance type. Use the name you see in `lsblk`.
 
### Step E — Format the disk (create a file system)
 
First check that it is empty:
 
```bash
sudo file -s /dev/nvme1n1
```
 
If the output says `data`, it has no file system. Now format it:
 
```bash
sudo mkfs -t ext4 /dev/nvme1n1
```
 
> ⚠️ **Never run `mkfs` on a disk that already has data.** It erases everything.
 
### Step F — Mount the disk
 
```bash
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
df -h
```
 
You should see `/data` with about 5 GB size.
 
### Step G — Write some data to test
 
```bash
cd /data
sudo touch hello.txt
echo "My first EBS data" | sudo tee hello.txt
ls
```
 
### Step H — (Optional) Make the mount permanent after reboot
 
The `mount` command is temporary. To auto-mount after every reboot:
 
```bash
sudo blkid /dev/nvme1n1          # copy the UUID shown
sudo nano /etc/fstab
```
 
Add this line at the end (replace the UUID with yours):
 
```text
UUID=xxxx-xxxx-xxxx  /data  ext4  defaults,nofail  0  2
```
 
Test it:
 
```bash
sudo umount /data
sudo mount -a
df -h
```
 
### Step I — Prove the data survives (Reattach to another instance)
 
1. Unmount inside the instance: `sudo umount /data`.
2. In console: **Volumes → select volume → Actions → Detach volume**.
3. Launch a second EC2 instance **in the same AZ**.
4. **Attach** the same volume to the new instance.
5. Run `lsblk`, then `sudo mkdir /data && sudo mount /dev/nvme1n1 /data` (**do not format again!**).
6. Run `cat /data/hello.txt`. Your data is still there ✅.
 
```text
   Step 1:  EBS -- attached --> ec1     (hello.txt saved)
   Step 2:  EBS -- detached --- ec1
   Step 3:  EBS -- attached --> ec2     (hello.txt still there!)
```
 
### Step J — Clean up (to avoid charges)
 
1. Detach and **delete the volume** (Actions → Delete volume).
2. **Terminate** the EC2 instances.
 
---
 
## 🔧 8. Practical 2 — Delete on Termination Setting
 
### While launching an instance
 
1. In **Launch instance → Configure storage → Advanced**, expand the volume.
2. Find **Delete on termination** (Yes / No).
3. Set it as you need and launch.
 
### For an already running instance
 
Using the console:
 
1. **EC2 → Instances →** select instance → **Storage** tab.
2. Check each volume's *Delete on termination* value.
 
Using the CLI:
 
```bash
aws ec2 modify-instance-attribute \
  --instance-id i-0123456789abcdef0 \
  --block-device-mappings '[{"DeviceName":"/dev/sdf","Ebs":{"DeleteOnTermination":false}}]'
```
 
### Test it
 
1. Attach an extra volume (Delete on termination = **No**).
2. Terminate the instance.
3. Go to **Volumes**. The extra volume is still there (**Available**), while the root volume is gone.
 
---
 
## 📸 9. EBS Snapshots
 
### The Problem
 
An EBS volume is stuck in **one AZ**. What if we want to copy our data to a **new AZ** or a **new Region**?
 
```text
                    Mumbai
   +-------------+  +-------------+  +-------------+
   |   AZ a      |  |   AZ b      |  |   AZ c      |
   |  [EBS1]     |  |             |  |             |   <--  How do we copy EBS1
   +-------------+  +-------------+  +-------------+        to another AZ?
```
 
### The Solution: Snapshot
 
A **snapshot** is a **point-in-time backup** of an EBS volume. You can create a new volume from a snapshot in **any AZ** (or copy the snapshot to **another Region** first).
 
```text
   [EBS1]  ----- create snapshot ----->  [ Snapshot ]  ----- create volume ----->  [EBS2]
   (AZ a)                                (stored safely                            (AZ b / c
                                          by AWS)                                   or other Region)
```
 
> **💡 Real-Life Example:**  
> A snapshot is like taking a **photo of your whiteboard** before erasing it. You can recreate the exact same whiteboard later, even in a different room (AZ) or a different building (Region).
 
### Key Facts About Snapshots
 
- **Incremental:** The first snapshot copies all data. Later snapshots only store the **changed blocks**, which saves time and money.
  - *Analogy:* Like a Google Docs version history that stores only what changed.
- **Stored in AWS-managed S3** (you do not see it in your S3 bucket).
- You can **create a volume of the same or bigger size** from a snapshot.
- Snapshots can be **encrypted**, **copied across Regions**, and **shared with other AWS accounts**.
- You can **automate** snapshots with **Amazon Data Lifecycle Manager (DLM)** or AWS Backup (e.g., daily at 2 AM, keep for 7 days).
- Deleting an EC2 instance does **not** delete its snapshots.
 
---
 
## 🧪 10. Practical 3 — Copy EBS to Another AZ Using a Snapshot
 
### Goal
 
Move data from `EBS1` in `ap-south-1a` to a new volume `EBS2` in `ap-south-1b`.
 
```text
 [1] Select EBS1  -->  [2] Create Snapshot  -->  [3] Create Volume from Snapshot (AZ b)
                                                         |
                                  [5] Check data  <-- [4] Attach to EC2 in AZ b
```
 
### Steps
 
**Step 1 — Create the snapshot**
 
1. Go to **EC2 → Elastic Block Store → Volumes**.
2. Select `EBS1` → **Actions → Create snapshot**.
3. Add a description (e.g., `ebs1-backup-dec`) and click **Create snapshot**.
4. Go to **Snapshots** and wait until the status is **Completed**.
 
**Step 2 — Create a new volume from the snapshot in a different AZ**
 
1. In **Snapshots**, select your snapshot → **Actions → Create volume from snapshot**.
2. Choose the volume type, size (same or larger), and the **new AZ** (`ap-south-1b`).
3. Click **Create volume**. This is `EBS2`.
 
**Step 3 — Attach and use**
 
1. Launch (or use) an EC2 instance in `ap-south-1b`.
2. **Volumes → select EBS2 → Actions → Attach volume**.
3. Connect to the instance, then **mount without formatting** (the file system is already there):
 
```bash
lsblk
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
ls /data
```
 
You should see the same files as `EBS1` ✅.
 
---
 
## 🌍 11. Practical 4 — Copy EBS to Another Region
 
### Goal
 
Copy data from **Mumbai (`ap-south-1`)** to **Singapore (`ap-southeast-1`)**.
 
```text
   Mumbai                                           Singapore
 +---------+     create     +----------+   copy    +----------+   create   +---------+
 |  EBS1   | ------------>  | Snapshot | --------> | Snapshot | ---------> |  EBS2   |
 +---------+    snapshot    +----------+  (region) |  (copy)  |   volume   +---------+
```
 
### Steps
 
1. Create a snapshot of `EBS1` in Mumbai (as in Practical 3, Step 1).
2. In **Snapshots**, select it → **Actions → Copy snapshot**.
3. Choose **Destination Region** = `Asia Pacific (Singapore)`. Add a description (and enable encryption if needed) → **Copy snapshot**.
4. Switch the Console region (top-right) to **Singapore** and wait for the copied snapshot to be **Completed**.
5. Select it → **Actions → Create volume from snapshot**, pick an AZ in Singapore (e.g., `ap-southeast-1a`).
6. Attach it to an EC2 instance in that AZ and mount it.
 
> **💡 Real-Life Example:**  
> A company wants a **disaster recovery** setup. If the whole Mumbai region has a problem, they can start their servers in Singapore using the copied snapshot.
 
---
 
## 📈 12. Bonus Practical — Increase the Size of a Volume (No Downtime)
 
The slides say EBS is scalable with no data loss and no restart. Here is how.
 
1. **EC2 → Volumes →** select volume → **Actions → Modify volume**.
2. Increase the **Size** (e.g., 5 → 10 GiB) → **Modify**.
3. Wait until the state is **in-use (optimizing)** or completed. 
4. Connect to the instance and extend the partition and file system:
 
```bash
lsblk                                   # disk shows 10G now
sudo growpart /dev/nvme1n1 1            # only if the disk has a partition
sudo resize2fs /dev/nvme1n1             # for ext4
# For XFS file systems use:  sudo xfs_growfs -d /data
df -h                                   # verify new size
```
 
> **💡 Real-Life Example:**  
> Like a parking lot that is full. You extend the lot (increase volume size) and then repaint the lines (resize the file system) so cars can actually use the new space.
 
> ⚠️ Wait about 6 hours between two modifications of the same volume. Also remember that you **cannot shrink** a volume.
 
---
 
## 💰 13. EBS Pricing Notes (Simple View)
 
- You pay for the **size you provision** (GB per month), **even if you do not use all of it**.
- You pay extra for **provisioned IOPS/throughput** (io1/io2, and gp3 above baseline).
- You pay for **snapshot storage** (only changed data after the first snapshot).
- A detached volume **still costs money**. Delete unused volumes.
 
> **💡 Real-Life Example:**  
> Like renting a 1 TB storage unit. You pay for the whole unit every month, even if you only put 100 GB of stuff in it.
 
---
 
## 🆚 14. EBS vs Instance Store (Common Confusion)
 
| Feature | EBS | Instance Store |
| :--- | :--- | :--- |
| **Data after stop/terminate** | Kept (if volume not deleted) | **Lost** |
| **Location** | Network-attached storage | Physical disk on the host |
| **Can move to another EC2** | ✅ Yes | ❌ No |
| **Best for** | OS, databases, important data | Temporary cache, scratch data |
| **Analogy** | External hard drive | RAM / temporary desk space |
 
---
 
## ✅ 15. Quick Revision Summary
 
| # | Point |
| :---: | :--- |
| 1 | EBS = virtual hard drive for EC2 (block storage). |
| 2 | Data persists even if EC2 is stopped or terminated (unless "Delete on termination" removes it). |
| 3 | One EC2 can have **many** EBS volumes; one EBS goes to **one** EC2 at a time (Multi-Attach only on io1/io2). |
| 4 | EBS is **AZ-specific**. EC2 and EBS must be in the **same AZ**. |
| 5 | Built-in replication **within the same AZ**. |
| 6 | Types: **gp2/gp3** (general), **io1/io2** (high IOPS), **st1** (throughput HDD), **sc1** (cold HDD). |
| 7 | Supports **encryption** and **snapshots**. |
| 8 | Can be **resized** (only increased) with **no downtime** and **no data loss**. |
| 9 | Root volume: Delete on termination = **Yes** by default. Extra volumes: **No**. |
| 10 | To copy EBS to another AZ or Region: **Snapshot → (Copy) → Create volume**. |
| 11 | Snapshots are **incremental** and stored in S3 (managed by AWS). |
| 12 | New volume must be **formatted once** (`mkfs`) and **mounted**. Never format a volume that already has data. |
 
---
 
## 🎯 16. Common Interview Questions
 
1. **What is EBS?** A persistent block storage service for EC2, like a virtual hard disk.
2. **Can we attach an EBS volume in one AZ to an EC2 instance in another AZ?** No. Take a snapshot and create a new volume in the target AZ.
3. **How do you move an EBS volume to another region?** Create a snapshot, copy it to the target region, create a volume from it.
4. **What happens to EBS when EC2 is terminated?** Root volume is deleted by default; additional volumes are kept by default.
5. **Which volume type for a production database?** `io2` (or `gp3` for moderate needs).
6. **Can we reduce EBS size?** No. Create a smaller volume, copy the data, and swap.
7. **Are snapshots full copies every time?** No, they are incremental after the first one.
8. **Difference between EBS and S3?** EBS is block storage attached to EC2 (like a hard disk). S3 is object storage accessed over the internet (like Google Drive).
 
