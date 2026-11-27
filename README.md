# we# ☁️ Web Application Deployment with Amazon RDS (Custom 2-Tier AWS Architecture)

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Custom%20VPC-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS VPC"/>
  <img src="https://img.shields.io/badge/Amazon%20EC2-Ubuntu%2024.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu EC2"/>
  <img src="https://img.shields.io/badge/Web%20Server-Apache2-D22128?style=for-the-badge&logo=apache&logoColor=white" alt="Apache2"/>
  <img src="https://img.shields.io/badge/Amazon%20RDS-MySQL%208.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="Amazon RDS MySQL"/>
  <img src="https://img.shields.io/badge/Region-us--east--1-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="Region us-east-1"/>
  <img src="https://img.shields.io/badge/Status-Verified%20%26%20Live-2EA44F?style=for-the-badge" alt="Status Live"/>
</p>

---

## 📌 Business Scenario & Objective

A company requires a secure, production-grade **2-Tier Web Application** on Amazon Web Services (AWS):
* The **Web Tier (Amazon EC2)** must be publicly accessible over HTTP (`Port 80`) to serve a customized web application.
* The **Database Tier (Amazon RDS for MySQL)** must remain **strictly private** inside isolated subnets with **Public Accessibility disabled**, accepting TCP `Port 3306` connections **exclusively** from the EC2 application server's Security Group.

---

## 🏗️ System Architecture Diagram

> *Rendered natively in GitHub using Mermaid.js*

```mermaid
flowchart TB
    User(["🌐 Internet Users / Browser"])

    subgraph AWS ["☁️ AWS Cloud — Region: us-east-1 (N. Virginia)"]
        IGW["🚪 Internet Gateway<br/>igw-0410936aa7de997ca"]

        subgraph VPC ["🔒 Custom VPC: webappvpc (vpc-0df78ee2c79dc8e06) | CIDR: 10.0.0.0/16"]
            RT["🗺️ Public Route Table: publicRT<br/>rtb-0455abd2fa51feda0<br/>0.0.0.0/0 ➔ IGW"]

            subgraph AZ1 ["Availability Zone: us-east-1a"]
                subgraph PubSub ["🟢 Public Subnet: publicsubnet1<br/>subnet-0f223dd712815b185 | 10.0.1.0/24"]
                    EC2["🖥️ EC2: WEBAPPEC2 (Ubuntu)<br/>i-0af7b221c3a3f8167<br/>Public IP: 98.81.108.197<br/>Private IP: 10.0.1.156<br/>SG: WEBAPPSG (sg-012e8d0a034e69577)"]
                end

                subgraph PrivSub1 ["🔴 Private Subnet 1: myprivatesubnet<br/>subnet-004896da0fb0a9817 | 10.0.2.0/24"]
                    RDS[("🗄️ Amazon RDS MySQL: appdb<br/>db.t4g.micro | Public Access: NO<br/>SG: rds-ec2-2 (sg-06eeb769dd25965a7)<br/>DB: company_db | Table: customers")]
                end
            end

            subgraph AZ2 ["Availability Zone: us-east-1b"]
                subgraph PrivSub2 ["🔴 Private Subnet 2: myprivatesubnet2<br/>subnet-0fbbb45d048e04fa0 | 10.0.3.0/24"]
                    Standby["🛡️ RDS DB Subnet Group<br/>privatedbsubnetgroup<br/>(Multi-AZ Coverage)"]
                end
            end
        end
    end

    User -->|"HTTP (Port 80) / SSH (Port 22)"| IGW
    IGW --> RT
    RT --> EC2
    EC2 -->|"MySQL TCP Port 3306<br/>(SG-to-SG Whitelist Only)"| RDS
    RDS -.->|"DB Subnet Group"| Standby
```

---

## 🔄 Network Traffic Flow

```text
[ Internet User ]
       │
       │  HTTP :80 (Web Page) / SSH :22 (Admin)
       ▼
[ Internet Gateway: igw-0410936aa7de997ca ]
       │
       ▼
[ Public Route Table: rtb-0455abd2fa51feda0 (0.0.0.0/0 -> IGW) ]
       │
       ▼
[ Public Subnet: subnet-0f223dd712815b185 (10.0.1.0/24) ]
       │
       ▼
[ EC2 Instance: i-0af7b221c3a3f8167 | Apache2 Web Server ]
       │  (Security Group: sg-012e8d0a034e69577)
       │
       │  Private Internal MySQL Connection (TCP :3306)
       ▼
[ Private DB Subnet Group: privatedbsubnetgroup (10.0.2.0/24 & 10.0.3.0/24) ]
       │
       ▼
[ Private RDS MySQL: appdb | Publicly Accessible: NO ]
       (Security Group: sg-06eeb769dd25965a7 -> Allows :3306 ONLY from sg-012e8d0a034e69577)
```

---

## 📋 AWS Resource Inventory

| Component | Resource Name | AWS Resource ID / Value | Configuration / CIDR |
| :--- | :--- | :--- | :--- |
| **Custom VPC** | `webappvpc` | `vpc-0df78ee2c79dc8e06` | `10.0.0.0/16` (DNS Hostnames Enabled) |
| **Internet Gateway** | `webapp-igw` | `igw-0410936aa7de997ca` | Attached to `vpc-0df78ee2c79dc8e06` |
| **Public Route Table** | `publicRT` | `rtb-0455abd2fa51feda0` | `0.0.0.0/0` ➔ `igw-0410936aa7de997ca` |
| **Public Subnet** | `publicsubnet1` | `subnet-0f223dd712815b185` | `10.0.1.0/24` (`us-east-1a`, Auto-Assign Public IP) |
| **Private Subnet 1** | `myprivatesubnet` | `subnet-004896da0fb0a9817` | `10.0.2.0/24` (`us-east-1a`, No IGW Route) |
| **Private Subnet 2** | `myprivatesubnet2` | `subnet-0fbbb45d048e04fa0` | `10.0.3.0/24` (`us-east-1b`, No IGW Route) |
| **EC2 Instance** | `WEBAPPEC2` | `i-0af7b221c3a3f8167` | Ubuntu LTS (`t3.micro`), Public IP: `98.81.108.197` |
| **EC2 Security Group** | `WEBAPPSG` | `sg-012e8d0a034e69577` | Inbound: HTTP `80`, SSH `22` |
| **RDS Security Group** | `rds-ec2-2` | `sg-06eeb769dd25965a7` | Inbound: MySQL `3306` from `sg-012e8d0a034e69577` |
| **RDS DB Subnet Group** | `privatedbsubnetgroup` | Multi-AZ (`us-east-1a`, `us-east-1b`) | `10.0.2.0/24`, `10.0.3.0/24` |
| **RDS Database** | `appdb` | `db.t4g.micro` (MySQL 8.4) | **Publicly Accessible: No** (Private Only) |

---

## 🛡️ Security Architecture (Least Privilege)

| Security Group | ID | Inbound Rule | Port / Protocol | Source | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WEBAPPSG** | `sg-012e8d0a034e69577` | HTTP | `80 / TCP` | `0.0.0.0/0` | Public access to Apache web page |
| **WEBAPPSG** | `sg-012e8d0a034e69577` | SSH | `22 / TCP` | Approved Admin / EC2 Connect | Secure server administration |
| **rds-ec2-2** | `sg-06eeb769dd25965a7` | MySQL/Aurora | `3306 / TCP` | `sg-012e8d0a034e69577` | **SG-to-SG isolation** — blocks all public/external DB traffic |

---

## ⚙️ Step-by-Step Implementation

### 1. Custom VPC & Networking
* Created custom VPC `webappvpc` (`10.0.0.0/16`) with DNS hostnames enabled.
* Provisioned one public subnet (`10.0.1.0/24` in `us-east-1a`) and two private subnets across distinct Availability Zones (`10.0.2.0/24` in `us-east-1a` and `10.0.3.0/24` in `us-east-1b`) to satisfy Amazon RDS Multi-AZ subnet group requirements.
* Attached Internet Gateway `igw-0410936aa7de997ca` and configured `publicRT` (`rtb-0455abd2fa51feda0`) to route `0.0.0.0/0` to the Internet Gateway exclusively for `publicsubnet1`.

### 2. Web Server Setup (Ubuntu EC2 + Apache2)
Connected to `WEBAPPEC2` (`i-0af7b221c3a3f8167`) and installed Apache2 and the MySQL client:

```bash
sudo apt update && sudo apt install -y apache2 mysql-client
sudo systemctl enable --now apache2
```

Deployed the customized competition HTML page to `/var/www/html/index.html` and verified public reachability via `http://98.81.108.197`.

### 3. Private Amazon RDS MySQL Connectivity & SQL Verification
Connected securely from the EC2 instance to the private RDS endpoint over internal VPC networking (Port `3306`):

```bash
mysql -h appdb.cej0aum6889m.us-east-1.rds.amazonaws.com -u admin -p
```

Executed the required database schema and data validation queries:

```sql
CREATE DATABASE company_db;
USE company_db;

CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL
);

INSERT INTO customers (name, email) VALUES
    ('komal dhawande', 'koko@example.com'),
    ('himanshu dhawandel', 'hie@example.com');

SELECT * FROM customers;
```

#### ✅ Verified Output
```text
+----+--------------------+------------------+
| id | name               | email            |
+----+--------------------+------------------+
|  1 | komal dhawande     | koko@example.com |
|  2 | himanshu dhawandel | hie@example.com  |
+----+--------------------+------------------+
2 rows in set (0.01 sec)
```

---

## 🎯 Expected Outcomes Achieved

- [x] **Public Web Tier:** Customized Apache HTML page is live and reachable via EC2 public endpoint (`http://98.81.108.197`).
- [x] **Private Database Tier:** Amazon RDS MySQL (`appdb`) is isolated in private subnets (`10.0.2.0/24`, `10.0.3.0/24`) with **Public Accessibility: Disabled**.
- [x] **Strict Security Group Chaining:** Port `3306` on `rds-ec2-2` (`sg-06eeb769dd25965a7`) accepts traffic exclusively from `WEBAPPSG` (`sg-012e8d0a034e69577`).
- [x] **End-to-End DB Verification:** Successfully connected from EC2 to RDS, created `company_db` and `customers`, inserted 2 records, and retrieved them.

---

## 👩‍💻 Author

**Komal Yadavrao Dhavande**  
*Cloud Computing & AWS Infrastructure*b-application-with-RDS-
