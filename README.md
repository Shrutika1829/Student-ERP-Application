# 🎓 Student ERP Application - 3 Tier Architecture on AWS

> A cloud-based **Student ERP Application** built using **Node.js**, **Java Spring Boot**, and **Amazon RDS (MariaDB)** following a **3-Tier Architecture** on AWS.

---

## 📌 Project Overview

The Student ERP Application is deployed using a **3-Tier Architecture**, where each layer has a separate responsibility.

- **Presentation Layer** → Node.js Frontend
- **Application Layer** → Java Spring Boot Backend
- **Database Layer** → Amazon RDS (MariaDB)

This architecture improves **security**, **scalability**, and **maintainability** by separating concerns across different layers.

---

## 🏗️ Architecture

```text
                    👤 User
                       │
                       ▼
        ┌─────────────────────────┐
        │    Node.js Frontend     │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │ Java Spring Boot API    │
        │      (EC2 Instance)      │
        └─────────────────────────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │ Amazon RDS (MariaDB)     │
        └─────────────────────────┘
```

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Java 17 | Backend |
| Spring Boot | REST API |
| Maven | Build Tool |
| Node.js | Frontend |
| npm | Package Manager |
| MariaDB | Database |
| Amazon EC2 | Backend Hosting |
| Amazon RDS | Managed Database |
| AWS Security Groups | Firewall |

---

# ☁️ AWS Services Used

- Amazon EC2
- Amazon RDS (MariaDB)
- Security Groups
- VPC
- Internet Gateway
- Route Tables

---

# 🚀 Step 1 - Create Amazon RDS Database

## Objective

Create a managed MariaDB database that will be used by the Student ERP backend application.

Amazon RDS eliminates the need to install and manage a database server manually.

---

## Configuration

| Setting | Value |
|----------|-------|
| Database Engine | MariaDB |
| Engine Version | 11.8.8 |
| Database Creation | Standard (Full Configuration) |
| Template | Free Tier |
| DB Identifier | `db-instance` |
| Master Username | `admin` |
| Credentials | Self Managed |
| Instance Type | `db.t3.micro` |
| Storage | 30 GB GP3 |
| Network | IPv4 |
| VPC | Default |
| Security Group | CBZ-sg |

---

# 🚀 Step 2 - Launch Backend EC2 Instance

Launch an Ubuntu EC2 instance to host the backend application.

| Setting | Value |
|----------|-------|
| AMI | Ubuntu |
| Instance Type | c7i.flex.large |
| Instance Name | Student-ERP-App |
| Key Pair | CBZ-key |
| Security Group | CBZ-sg |

---

# 🚀 Step 3 - Install MySQL Client

Update the package list.

```bash
sudo apt update
```

Install MySQL client.

```bash
sudo apt install mysql-client -y
```

---

# 🚀 Step 4 - Connect to Amazon RDS

### First Attempt

```bash
mysql -u admin -p
```

### ❌ Error

```text
ERROR 2002 (HY000):
Can't connect to local MySQL server through socket
'/var/run/mysqld/mysqld.sock'
```

### Root Cause

The MySQL client attempted to connect to a **local database server**.

Since the database is hosted on **Amazon RDS**, there is no MySQL server running on the EC2 instance.

### Solution

Connect using the RDS endpoint.

```bash
mysql -h <RDS_ENDPOINT> -u admin -p
```

Example

```bash
mysql -h db-instance.c0d8qmy4spb0.us-east-1.rds.amazonaws.com -u admin -p
```

---

# 🚀 Step 5 - Database Connection Timeout

After executing the command, the terminal became unresponsive.

### Root Cause

Port **3306** was blocked in the RDS Security Group.

### Solution

Navigate to the RDS Security Group.

Add the following inbound rule.

| Type | Port | Source |
|------|------|--------|
| MySQL/Aurora | 3306 | EC2 Security Group (CBZ-sg) |

After enabling port **3306**, the EC2 instance connected successfully.

---

# 🚀 Step 6 - Create Database

Create a new database.

```sql
CREATE DATABASE student_db;
```

Select the database.

```sql
USE student_db;
```

Create the required table.

```sql
CREATE TABLE students (
    -- Student table columns
);
```

---

# 🚀 Step 7 - Clone Backend Repository

```bash
git clone <REPOSITORY_URL>

cd <PROJECT_FOLDER>
```

---

# 🚀 Step 8 - Install Java 17

```bash
sudo apt update

sudo apt install openjdk-17-jdk -y
```

Verify installation.

```bash
java -version
```

---

# 🚀 Step 9 - Install Maven

```bash
sudo apt install maven -y
```

Verify installation.

```bash
mvn -version
```

---

# 🚀 Step 10 - Configure Database Connection

Open the configuration file.

```bash
vim src/main/resources/application.properties
```

Update the datasource configuration.

```properties
server.port=8080

spring.datasource.url=jdbc:mariadb://<RDS_ENDPOINT>:3306/student_db

spring.datasource.username=admin

spring.datasource.password=<DATABASE_PASSWORD>
```

Save the file.

---

# 🚀 Step 11 - Build the Backend

```bash
mvn clean package
```

This command:

- Cleans previous builds
- Downloads dependencies
- Compiles source code
- Runs test cases
- Creates an executable JAR file

---

# 🚀 Step 12 - Run the Application

Navigate to the target directory.

```bash
cd target
```

Run the generated JAR file.

```bash
java -jar <jar-file-name>.jar
```

---

# 🐞 Issue Encountered

During the Maven build, the following error occurred.

```text
BUILD FAILURE

Failed to execute goal
org.apache.maven.plugins:maven-surefire-plugin:test
```

Spring Boot also reported:

```text
Failed to determine a suitable driver class
```

---

# 🔍 Troubleshooting

## Verify MariaDB JDBC Driver

Ensure the following dependency exists in `pom.xml`.

```xml
<dependency>
    <groupId>org.mariadb.jdbc</groupId>
    <artifactId>mariadb-java-client</artifactId>
</dependency>
```

---

## Verify Database Configuration

```properties
spring.datasource.url=jdbc:mariadb://<RDS_ENDPOINT>:3306/student_db

spring.datasource.username=admin

spring.datasource.password=<DATABASE_PASSWORD>
```

---

## Verify Configuration File

```bash
cat src/main/resources/application.properties
```

---

## View Maven Test Report

```bash
cat target/surefire-reports/*.txt
```

---

## Run Maven in Debug Mode

```bash
mvn test -X
```

---

# 📚 Learning Outcomes

- Created an Amazon RDS MariaDB instance.
- Connected an EC2 instance to RDS.
- Configured Security Groups for secure communication.
- Installed Java 17 and Maven.
- Configured Spring Boot database properties.
- Built a Java application using Maven.
- Generated an executable JAR file.
- Troubleshot database connectivity and build issues.

---

# 🎯 Interview Questions

### Why use Amazon RDS instead of installing MariaDB on EC2?

Amazon RDS is a managed database service that automates backups, patching, monitoring, and scaling while reducing operational overhead.

---

### Why did `mysql -u admin -p` fail?

Because the MySQL client tried to connect to a local MySQL server instead of the remote Amazon RDS instance.

---

### Why is port 3306 required?

Port **3306** is the default port for MySQL and MariaDB. It allows the backend application to communicate with the RDS database.

---

### What does `mvn clean package` do?

- Cleans previous build artifacts.
- Downloads dependencies.
- Compiles the project.
- Executes tests.
- Packages the application into an executable JAR.

---

### Why did Spring Boot throw `Failed to determine a suitable driver class`?

Spring Boot could not initialize the datasource because it was unable to locate a suitable JDBC driver or the datasource configuration was incorrect.

---

# 📌 Current Project Status

| Task | Status |
|------|--------|
| Amazon RDS Created | ✅ Completed |
| EC2 Instance Launched | ✅ Completed |
| Database Connected | ✅ Completed |
| Database Created | ✅ Completed |
| Java Installed | ✅ Completed |
| Maven Installed | ✅ Completed |
| Backend Repository Cloned | ✅ Completed |
| Backend Configuration | ✅ Completed |
| Maven Build | ⚠️ In Progress |
| Frontend Deployment | ⏳ Pending |
| Load Balancer | ⏳ Pending |
| Auto Scaling | ⏳ Pending |

---

⭐ **This project is part of my AWS & DevOps learning journey, demonstrating the deployment of a production-style 3-tier architecture on AWS.**
