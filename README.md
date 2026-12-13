# ☁️ AWS EC2 + Amazon RDS MySQL | Cloud-Hosted Student Management System

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud%20Computing-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/EC2-Amazon%20Linux%202023-orange?style=for-the-badge&logo=amazonaws" />
  <img src="https://img.shields.io/badge/Database-MySQL-blue?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Backend-Node.js-green?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-Express.js-black?style=for-the-badge&logo=express&logoColor=white" />
</p>

<p align="center">
  <b>A practical cloud computing project demonstrating secure database connectivity, AWS infrastructure configuration, and a web-based student management application.</b>
</p>

---

## 🚀 Project Overview

This project demonstrates how to build and deploy a cloud-based database application using **Amazon Web Services (AWS)**.

The application is hosted on an Amazon EC2 instance and connected to a privately accessible Amazon RDS MySQL database. A Node.js and Express.js backend handles database operations, while a single-page web interface allows users to manage student records through a browser.

The project covers the complete workflow, from launching AWS infrastructure and configuring network security to deploying a working application and verifying database operations.

### ✨ Key Highlights

- ☁️ Deployed a Node.js web application on Amazon EC2.
- 🗄️ Configured Amazon RDS with MySQL.
- 🔐 Established private EC2-to-RDS database connectivity.
- 🌐 Configured AWS Security Groups for controlled network access.
- 🔄 Implemented student record insertion, retrieval and deletion.
- 🧪 Verified application operations directly against the RDS database.
- 📊 Built a browser-based Student Database Management Interface.

---

## 🏗️ System Architecture

The project follows a three-layer cloud architecture:

```text
                 ┌──────────────────────┐
                 │       USER           │
                 │      Browser         │
                 └──────────┬───────────┘
                            │
                            │ HTTP :3000
                            ▼
                 ┌──────────────────────┐
                 │    AMAZON EC2        │
                 │  Amazon Linux 2023   │
                 │                      │
                 │   Node.js Server     │
                 │   Express.js API     │
                 │                      │
                 └──────────┬───────────┘
                            │
                            │ MySQL TCP :3306
                            ▼
                 ┌──────────────────────┐
                 │   AMAZON RDS         │
                 │    MySQL Database    │
                 │                      │
                 │     college_db       │
                 │                      │
                 │      students        │
                 │                      │
                 └──────────────────────┘
```

### Architecture Workflow

1. Users access the application through the EC2 public IPv4 address.
2. The Node.js/Express server receives HTTP requests on port `3000`.
3. The backend communicates with Amazon RDS using the MySQL protocol.
4. RDS processes database queries on port `3306`.
5. The application displays the retrieved student records.

**Security Design:** The web application is accessible through EC2, while the RDS database remains private and accepts database traffic from the EC2 security group.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Amazon EC2 | Cloud application hosting |
| Amazon RDS | Managed relational database |
| MySQL | Database management |
| Amazon Linux 2023 | EC2 operating system |
| Node.js | Backend runtime |
| Express.js | Backend web framework |
| mysql2 | MySQL database connectivity |
| HTML, CSS, JavaScript | Frontend interface |
| AWS VPC | Cloud networking |
| AWS Security Groups | Network access control |
| npm | Package management |

---

## ⚙️ AWS Infrastructure Configuration

The following AWS resources were configured for this project.

| Configuration | Value |
|---|---|
| AWS Region | Asia Pacific (Mumbai) |
| Region Code | ap-south-1 |
| EC2 Instance | RDBS-DB-Connect |
| Operating System | Amazon Linux 2023 |
| Instance Type | t3.micro |
| Availability Zone | ap-south-1b |
| RDS Identifier | rds-mysql-db |
| Database Engine | MySQL Community |
| Database Name | college_db |
| Database User | admin |
| Database Port | 3306 |
| Application Port | 3000 |
| RDS Public Access | Disabled |
| Deployment | Single-AZ |

---

## 🔐 Security Group Configuration

Security Groups were configured to control communication between the browser, EC2 and RDS.

| Resource | Port | Protocol | Purpose |
|---|---:|---|---|
| EC2 | 3000 | TCP | Web application access |

### 1. Student Management Dashboard

A single-page web application provides an interface to manage student records stored in Amazon RDS.


### 2. INSERT Operation


Users can add student records by providing:

- Student Name
- Course

- Age
- Email

The backend receives the submitted data and inserts it into the MySQL database.


### 3. SELECT Operation


The application retrieves student records from the RDS database and displays them in a table.


### 4. DELETE Operation


Users can delete a selected student record using its ID. A confirmation prompt is displayed before deletion.

### 5. Database Verification


Database operations are verified directly using the MySQL client connected to Amazon RDS.


---

## 🗄️ Database Structure

**Database:** `college_db`


**Table:** `students`


The application uses the students table to store and retrieve student information.

Example SQL workflow:


```sql
CREATE DATABASE college_db;

    name VARCHAR(100) NOT NULL,
    course VARCHAR(100),
    age INT,
    email VARCHAR(150),
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

### Verify Student Records

```sql
```


## 🚀 Deployment Guide

### Step 1: Launch Amazon EC2

1. Open the AWS Management Console.
3. Launch an Amazon Linux 2023 instance.
4. Configure the required security group.
5. Connect using EC2 Instance Connect or SSH.


```bash
sudo dnf update -y


node --version

npm --version
```

### Step 3: Create the Application

```bash
mkdir rds-web-app

cd rds-web-app

npm init -y

npm install express mysql2 cors dotenv

### Step 4: Configure Database Connection

Create a `.env` file:

```env
PORT=3000

DB_HOST=your-rds-endpoint
DB_USER=admin
DB_PASSWORD=your-database-password
DB_NAME=college_db
DB_PORT=3306
```

**Note:** Replace the placeholder values with your actual configuration. Keep `.env` out of Git using `.gitignore`.
### Step 5: Start the Application

```bash
node server.js
```

The application runs on port `3000`.

### Step 6: Access the Application


```text
http://YOUR_EC2_PUBLIC_IP:3000
```

Replace `YOUR_EC2_PUBLIC_IP` with your EC2 instance's public IPv4 address.


## 📸 Project Screenshots


| Screenshot | Description |
|---|---|
| EC2 Instance | Running Amazon EC2 instance |
| RDS Configuration | MySQL database configuration |
| Database Connection | Successful MySQL connection |
| Student Dashboard | Web application interface |
| INSERT Operation | Adding student records |
| Database Verification | SQL SELECT output |

**Recommended:** Upload your screenshots into a GitHub folder named `screenshots/` and embed them using relative image paths.


```markdown
```

---

## 📊 Project Results
The following results were successfully demonstrated:

- EC2 instance launched and configured.
- Amazon RDS MySQL database created.
- Private EC2-to-RDS connectivity established.
- MySQL communication successfully configured on TCP 3306.
- Web application made accessible through port 3000.
- Student records inserted and retrieved successfully.
- DELETE operation performed through the web interface.
- Database records verified directly in Amazon RDS.

<details>
<summary><b>Final Project Architecture</b></summary>

```text
Browser
   |
   | HTTP :3000
   |
Amazon EC2
   |
   | Node.js + Express
   |
   | MySQL :3306
   |
Amazon RDS MySQL
   |
college_db.students
```

</details>

---

## 🔮 Future Enhancements

- Implement UPDATE functionality to complete CRUD operations.
- Add authentication and authorization.
- Introduce role-based access control.
- Integrate AWS Secrets Manager for credential management.
- Configure HTTPS with a custom domain.
- Implement monitoring and logging using Amazon CloudWatch.
- Explore Multi-AZ deployment for higher availability.

---

## 🎯 Learning Outcomes

Through this project, we gained practical experience with:

- AWS cloud infrastructure provisioning.
- EC2 instance deployment and management.
- Amazon RDS MySQL configuration.
- VPC networking and Security Groups.
- Private database connectivity.
- Node.js and Express backend development.
- SQL database operations.
- Cloud-hosted application deployment.
- Testing and troubleshooting distributed application connectivity.

---

## 👨‍💻 Project Contributors

**Group 19**

| Name |
|---|
| Krish Kumar |
| Nikhil Pal |
| Nikil Kumar |
| Krishna Upadhyay |

**Project:** AWS EC2 to Amazon RDS MySQL Connectivity and Web Application

**Region:** AWS Asia Pacific (Mumbai) — ap-south-1
- Node.js and Express application deployed on EC2.


---
![Student Dashboard](screenshots/student-dashboard.png)
Example:

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub.
| DELETE Operation | Removing student records |
| Security Groups | EC2-to-RDS connectivity rules |
Screenshots of the actual AWS deployment and application can be added here.

Built with ☁️ AWS, 💻 Node.js and 🗄️ MySQL.
---
Open the following URL in your browser:

```

**Learning Cloud Computing Through Practical Implementation.**
sudo dnf install nodejs npm -y
### Step 2: Install Node.js and npm
2. Navigate to Amazon EC2.
---
SELECT * FROM students;
);
USE college_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,

