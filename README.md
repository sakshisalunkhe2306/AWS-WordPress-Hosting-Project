# AWS WordPress Hosting Project

## About The Project

In this project, a WordPress website was hosted on an AWS EC2 instance using Amazon Linux.  
The setup includes Apache web server, MariaDB database, and PHP support to run WordPress successfully.

This project was created to gain hands-on experience in:
- AWS cloud services
- Linux administration
- Web hosting
- Database connectivity
- Server configuration

---

# Tools & Technologies

| Service/Tool | Usage |
|--------------|------|
| AWS EC2 | Virtual Cloud Server |
| Amazon Linux | Operating System |
| Apache (httpd) | Web Server |
| MariaDB 10.5 | Database Service |
| PHP | Backend Support |
| WordPress | CMS Platform |

---

# Workflow Architecture

```text
Client Browser
      ↓
Apache Web Server
      ↓
PHP Processing
      ↓
MariaDB Database
```

---

# Installation & Deployment Process

## 1. Create AWS EC2 Instance

- Launch Amazon Linux EC2 instance
- Allow HTTP and SSH traffic in security group

### Screenshot

![EC2](images/w1.png)

---

## 2. Connect Server Using SSH

Connected EC2 server using PEM key through Git Bash.

### Command

```bash
ssh -i my-key.pem ec2-user@public-ip
```

### Screenshot

![SSH](images/ww.png)

---

## 3. Update Linux Packages

Updated all existing packages before installation.

### Command

```bash
sudo yum update -y
```

---

## 4. Install Apache, PHP and MariaDB

Installed required packages for WordPress setup.

### Command

```bash
sudo yum install httpd mariadb105-server php -y
```

### Screenshot

![Installation](images/w2.png)

---

## 5. Start Services

Started Apache, MariaDB and PHP services.

### Commands

```bash
sudo systemctl start httpd
sudo systemctl start mariadb
sudo systemctl start php-fpm
```

Enabled services permanently.

```bash
sudo systemctl enable httpd
sudo systemctl enable mariadb
sudo systemctl enable php-fpm
```
![Installation](images/w3.png)
---

## 6. Download WordPress

Downloaded latest WordPress package from official website.

### Command

```bash
sudo wget https://wordpress.org/latest.tar.gz
```

### Screenshot

![Download](images/w4.png)

---

## 7. Extract WordPress Files

Extracted downloaded tar file.

### Command

```bash
sudo tar -xvzf latest.tar.gz
```

### Screenshot

![Extract](images/w5.png)

---

## 8. Configure Database

Logged into MariaDB and created WordPress database.

### Commands

```bash
sudo mysql
```

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
FLUSH PRIVILEGES;

CREATE DATABASE wordpress;

SHOW DATABASES;
```

Exit database.

```bash
exit;
```

### Screenshot

![Database](images/w6.png)

---

## 9. Install PHP MySQL Connector

Installed PHP MySQL connector package.

### Command

```bash
sudo yum install php8.5-myqlnd.x86_64 -y
```

![Installation](images/w7.png)
Restarted services.

```bash
sudo systemctl restart httpd
sudo systemctl restart mariadb
sudo systemctl restart php-fpm
```

---

## 10. Change Ownership & Move Files

Changed ownership permissions and moved WordPress folder into web root directory.

### Commands

```bash
sudo chown -R apache:apache wordpress
```

```bash
sudo mv wordpress/ /var/www/html/
```

### Screenshot

![Move Files](images/w8.png)

---

## 11. Access WordPress Website

Opened browser using EC2 public IP.

### URL

```text
http://your-public-ip/wordpress
```

### Screenshot

![WordPress Output](images/w9.png)
![WordPress Output](images/ww2.png)
![WordPress Output](images/www.png)
![WordPress Output](images/ww3.png)

---

# Project Highlights

- WordPress Website Deployment
- Cloud Hosting on AWS
- Apache Server Configuration
- Database Integration
- Linux Command Practice
- PHP Environment Setup

---

# Skills Learned

During this project, I learned:
- EC2 instance setup
- Linux server handling
- Apache configuration
- MariaDB database creation
- PHP integration with WordPress
- Hosting applications on cloud server

---

# Final Result

Successfully deployed a fully functional WordPress website on AWS EC2 using Apache, PHP, and MariaDB.  
This project enhanced my practical understanding of cloud computing and web server deployment.


