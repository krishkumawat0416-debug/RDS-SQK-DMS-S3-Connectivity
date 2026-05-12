# 🚀 AWS RDS MySQL → Amazon S3 Migration using AWS DMS

> **Real-world cloud data migration project** — Moving data from a live MySQL database on Amazon RDS to Amazon S3 using AWS Database Migration Service (DMS), with full CDC (Change Data Capture) replication enabled for automatic ongoing sync.

---

## 👨‍💻 About This Project

This project demonstrates a complete, production-style **database migration pipeline on AWS**. We didn't just follow documentation — we actually built every resource from scratch inside the AWS Console, wrote real SQL queries, configured IAM permissions, set up replication, and verified the output CSV files in S3.

Everything you see in this README is **hands-on work done live on AWS** — real screenshots, real data, real infrastructure.

---

## 🏗️ Architecture Overview

Here's the high-level flow of what we built:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        AWS Cloud (ca-central-1)                     │
│                                                                     │
│   ┌──────────────┐      ┌──────────────────┐     ┌──────────────┐  │
│   │  Amazon RDS  │      │    AWS DMS        │     │  Amazon S3   │  │
│   │  MySQL 8.x   │─────▶│  Replication     │────▶│   Bucket     │  │
│   │  database-1  │      │  Instance        │     │  (CSV files) │  │
│   │  (Source)    │      │  dms.t3.medium   │     │  (Target)    │  │
│   └──────────────┘      └──────────────────┘     └──────────────┘  │
│          │                       │                       │          │
│    MySQL Workbench          IAM Roles              LOAD*.csv        │
│    (SQL queries)       (dms-vpc-role +          CDC delta files     │
│                         dms-s3-role)                               │
└─────────────────────────────────────────────────────────────────────┘
```

### 🔄 Migration Flow (Step-by-Step)

```
  [1] Create RDS MySQL DB          →   database-1 (MySQL 8.x, ca-central-1b)
         ↓
  [2] Connect via MySQL Workbench  →   Write SQL, create tables, insert data
         ↓
  [3] Create S3 Bucket             →   my-dms-export-bucket1 (migration target)
         ↓
  [4] Set Up IAM Roles             →   dms-vpc-role + dms-s3-role with right policies
         ↓
  [5] Create DMS Replication       →   dms-instance (dms.t3.medium, Available ✅)
      Instance
         ↓
  [6] Configure Endpoints          →   Source: RDS MySQL  →  Target: S3
         ↓
  [7] Run Migration Task           →   Full Load → LOAD00000001.csv in S3 ✅
         ↓
  [8] Enable CDC Replication       →   New inserts auto-sync to S3 in real time
         ↓
  [9] Verify & Optimize            →   Confirm CSVs, delete DMS instance to save cost
```

---

## 🛠️ What We Built — Step by Step

---

### Step 1 — Create Amazon RDS MySQL Database

We started by spinning up a **MySQL 8.x database on Amazon RDS** through the AWS Console. This is our data source — the place where all our records live before migration.

**Key settings we used:**

| Setting | Value |
|---|---|
| Engine | MySQL Community 8.x |
| Instance class | db.t4g.micro |
| DB Identifier | `database-1` |
| Master Username | `admin` |
| Region | ca-central-1b |
| Public Access | Yes (for DMS connectivity) |

> 📌 **Why public access?** DMS needs to reach the RDS endpoint from its replication instance. In production, you'd use VPC peering instead.

**📸 Live Screenshot — Our RDS Instance on AWS:**

![AWS RDS MySQL database-1 running in AWS Console](Images/rds_setup.png)

As you can see, the database `database-1` is in **Available** status, running MySQL Community engine on `db.t4g.micro` in the `ca-central-1b` availability zone with 0 active connections at the time of the screenshot.

---

### Step 2 — Connect & Create Database Schema

Once the RDS instance was up, we connected to it using **MySQL Workbench** and created our database and tables.

```sql
-- Create the database
CREATE DATABASE dms_sample;
USE dms_sample;

-- Create the sample table
CREATE TABLE sample_table (
    id   INT PRIMARY KEY,
    name VARCHAR(100)
);

-- Insert initial records
INSERT INTO sample_table (id, name)
VALUES
    (1, 'Rahul'),
    (2, 'Amit'),
    (3, 'krish'),
    (4, 'golu');

-- Verify the data
SELECT * FROM sample_table;

-- Check MySQL version
SELECT VERSION();
```

**📸 Live Screenshot — MySQL Workbench connected to RDS with real data:**

![MySQL Workbench showing SQL queries and result grid with 4 rows](Images/mysql_workbench.png)

The result grid at the bottom confirms **4 rows successfully inserted**: Rahul, Amit, krish, and golu. This is the data that will be migrated to S3.

---

### Step 3 — Create Amazon S3 Bucket

Next, we created the S3 bucket that will act as our **migration destination**. This is where DMS will write CSV files containing our table data.

```
Bucket Name: my-dms-export-bucket1
Region:      ca-central-1
Versioning:  Disabled (for simplicity)
```

> 💡 The bucket structure after migration looks like:
> `my-dms-export-bucket1/dms-sample/sample_table/LOAD00000001.csv`

---

### Step 4 — Create IAM Roles

IAM roles are the **security backbone** of this setup. DMS needs permission to manage VPC networking and to write data into S3. We created two roles:

#### Role 1: `dms-vpc-role`
Allows DMS to manage network interfaces inside our VPC.
- Policy attached: `AmazonDMSVPCManagementRole`

#### Role 2: `dms-s3-role` (combined here as `dms-vpc-role` with both policies)
Allows DMS to read/write objects in S3.
- Policy attached: `AmazonS3FullAccess`

**📸 Live Screenshot — IAM Role with both policies attached:**

![IAM dms-vpc-role with AmazonDMSVPCManagementRole and AmazonS3FullAccess policies](Images/iam_roles.png)

Both policies are **AWS managed** and attached to the same role — `AmazonDMSVPCManagementRole` for VPC control and `AmazonS3FullAccess` for writing migrated data into S3.

---

### Step 5 — Create AWS DMS Replication Instance

The **DMS Replication Instance** is the engine that reads data from the source (RDS MySQL) and writes it to the target (S3). Think of it as the truck that physically moves the data.

**Configuration we used:**

| Setting | Value |
|---|---|
| Instance Name | `dms-instance` |
| Instance Class | `dms.t3.medium` |
| Engine Version | `3.6.1` |
| Allocated Storage | 30 GiB |
| Multi-AZ | No |
| Public Access | Yes |
| Availability Zone | ca-central-1d |

**📸 Live Screenshot — DMS Replication Instance running:**

![AWS DMS dms-instance showing Available status with dms.t3.medium class](Images/dms_instance.png)

The instance shows **✅ Available** status with 2 associated migration tasks attached to it. The public IP `16.52.217.195` is what allows it to reach our RDS endpoint.

---

### Step 6 — Configure Source & Target Endpoints

With the replication instance ready, we set up two **endpoints** — one pointing to RDS (source) and one pointing to S3 (target).

**Source Endpoint — RDS MySQL:**

| Setting | Value |
|---|---|
| Type | Source |
| Engine | MySQL |
| Identifier | `rds-source` |
| Host | RDS endpoint URL |
| Port | 3306 |
| SSL Mode | none |

**Target Endpoint — Amazon S3:**

| Setting | Value |
|---|---|
| Type | Target |
| Engine | Amazon S3 |
| Identifier | `s3-target` |
| Bucket Name | `my-dms-export-bucket1` |
| IAM Role | `dms-s3-role` |

---

### Step 7 — Create & Run the Migration Task

We created a **migration task** that tells DMS exactly what to move, from where, and to where.

**Task Settings:**

| Setting | Value |
|---|---|
| Task Identifier | `rds-to-s3-task` |
| Migration Type | Migrate existing data |
| Source Schema | `dms_sample` |
| Table filter | `%` (all tables) |

Once started, DMS performed a **Full Load** — reading all rows from `sample_table` and writing them as a CSV to S3.

---

### Step 8 — Verify Migrated Data in S3

After the task completed with **"Load complete"** status, we opened S3 and confirmed the files were there.

**📸 Live Screenshot — Migrated CSV files in S3:**

![Amazon S3 bucket showing LOAD00000001.csv and a CDC delta CSV file](Images/s3_bucket.png)

Two files are visible inside `my-dms-export-bucket1/dms-sample/sample_table/`:

| File | Description | Size |
|---|---|---|
| `LOAD00000001.csv` | Full load export (initial 4 rows) | 23.0 B |
| `20260512-095045036.csv` | CDC delta file (new row added after full load) | 9.0 B |

The presence of **both files** proves that both Full Load AND CDC replication worked perfectly! ✅

---

### Step 9 — Enable CDC (Change Data Capture)

CDC is what makes this a **real-time pipeline**, not just a one-time copy. After the full load, we created a second task with:

```
Migration Type: Migrate existing data and replicate ongoing changes
CDC Stop Mode:  Disabled (runs continuously)
```

To test it, we inserted a new row in MySQL:

```sql
INSERT INTO sample_table VALUES (4, 'golu');
```

Within seconds, DMS automatically detected the change and wrote a **new delta CSV** to S3 — no manual intervention needed. That's the `20260512-095045036.csv` file you see in the screenshot above.

---

## 💡 Key Learnings

Here's what we learned from doing this hands-on:

- **IAM roles matter a lot** — DMS will silently fail if the `dms-vpc-role` name isn't exactly right or the S3 policy is missing. We learned to always verify role names match AWS's expected naming convention.

- **Public access on RDS is needed for DMS** — Since our DMS instance has a public IP, the RDS security group must allow inbound traffic on port 3306 from that IP. Missing this = connection test fails.

- **CDC requires binary logging on MySQL** — AWS RDS enables this by default, but it's worth knowing. Without `binlog_format = ROW`, CDC won't capture changes correctly.

- **S3 folder structure is automatic** — DMS creates the path `bucket/schema/table/` on its own. You don't need to pre-create folders.

- **Cost tip: Delete the DMS instance first** — The replication instance (`dms.t3.medium`) is what costs money by the hour. Endpoints, tasks, IAM roles, and S3 are either free or nearly free to keep.

---

## 🧹 Billing Optimization

Once migration is verified, to stop billing:

```
✅ DELETE:   dms-instance  (this is the main cost driver)

✅ KEEP:     RDS instance   (small cost, but needed if still using DB)
✅ KEEP:     S3 bucket      (only charged for storage used)
✅ KEEP:     DMS Endpoints  (no charge when not in use)
✅ KEEP:     DMS Tasks      (no charge when stopped)
✅ KEEP:     IAM Roles      (always free)
```

---

## ✅ Final Summary — What We Accomplished

| # | Task | Status |
|---|---|---|
| 1 | Created RDS MySQL database on AWS | ✅ Done |
| 2 | Connected via MySQL Workbench & inserted data | ✅ Done |
| 3 | Created S3 bucket as migration target | ✅ Done |
| 4 | Configured IAM roles for DMS permissions | ✅ Done |
| 5 | Created DMS Replication Instance (dms.t3.medium) | ✅ Done |
| 6 | Set up Source (RDS) and Target (S3) endpoints | ✅ Done |
| 7 | Ran Full Load migration task | ✅ Done |
| 8 | Verified CSV files in S3 bucket | ✅ Done |
| 9 | Enabled CDC for real-time replication | ✅ Done |
| 10 | Optimized resources to reduce billing | ✅ Done |

---

## 🛠️ Tech Stack Used

- **Amazon RDS** — Managed MySQL 8.x database (source)
- **AWS DMS** — Database Migration Service (engine)
- **Amazon S3** — Object storage for CSV output (target)
- **AWS IAM** — Role-based access control
- **MySQL Workbench** — GUI client for writing SQL
- **AWS Console** — All infrastructure provisioned manually (no Terraform/CDK)

---

## 📁 Project Structure

```
aws-rds-dms-s3-migration/
├── README.md                    ← This file
├── screenshots/
│   ├── rds_setup.png            ← RDS database-1 on AWS Console
│   ├── mysql_workbench.png      ← SQL queries + result grid
│   ├── dms_instance.png         ← DMS replication instance
│   ├── iam_roles.png            ← IAM role with policies
│   └── s3_bucket.png            ← Migrated CSV files in S3
└── sql/
    └── setup.sql                ← Table creation + sample inserts
```

---

> 🙌 **This project was built entirely hands-on on AWS** — every screenshot is from a real, live AWS account. No simulations, no mocks.
