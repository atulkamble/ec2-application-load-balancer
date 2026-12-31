# 📖 Public Application Load Balancer with EC2 Web Servers

This guide walks you through deploying a public **Application Load Balancer (ALB)** in AWS with **2 EC2 instances** running a simple Apache web server. The ALB will distribute traffic to these instances.

---

## 📋 Prerequisites

* AWS Account
* AWS EC2 Key Pair (we'll create `webserver.pem`)
* Basic AWS Console access

---

## 🚀 Project Steps

### 1️⃣ Launch 3 EC2 Instances

* **Instance Type:** `t3.micro`
* **Key Pair:** Create a new key pair named `webserver.pem`
* **Security Group:**
  Allow the following:

  * SSH (22)
  * HTTP (80)
  * HTTPS (443)

---

### 2️⃣ Add User Data (Startup Script)

While launching instances, in the **Advanced Details** section, paste the following **User Data** script:

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Web Server Running</h1> <h2>Hostname: $(hostname)</h2>" > /var/www/html/index.html
```

This will install Apache, start the webserver, and set a custom welcome page showing the instance hostname.

---

### 3️⃣ Create a Target Group

* Go to **Target Groups** in EC2 Console
* Click **Create Target Group**
* Type: `Instances`
* Protocol: HTTP (80)
* Health Check Path: `/index.html`
* Register the **3 EC2 instances** launched earlier >> Select include as pending below

---

###  4️⃣ Create an Application Load Balancer

* Go to **EC2 Console** → **Load Balancers**
* Click **Create Load Balancer**
* Select **Application Load Balancer**
* Name it `my-load-balancer`
* Scheme: `internet-facing`
* Select AlL AZ for mapping
* Listener: HTTP (80)
* Choose the same **Security Group** you created earlier

### 5️⃣ Associate Target Group to Load Balancer

* Select previously created Target Group while Launching Load Balancer

---
### 6️⃣ Associate Target Group to Load Balancer

* Check Security Group of Load Balancer
* Add Rule >> Inbound >> http, https

---

### 7 Test the Setup

* Copy the **DNS name** of the Load Balancer (from Load Balancer details)
* Open it in your browser:
  `http://<load-balancer-dns-name>`
* example: http://myloadbalancer-427065014.us-east-1.elb.amazonaws.com/  

You should see a message like:
```
Web Server Running 
Hostname: ip-172-31-30-133.ec2.internal
```

---

## 🧹 Clean Up

After testing, delete the following resources to avoid charges:

1. **Deregister instances** from the target group
2. **Delete the target group**
3. **Delete the Load Balancer**
4. **Terminate the EC2 instances**

---

## 📌 Notes

* You can repeat this process to scale horizontally by adding more EC2 instances to the target group.
* ALB automatically balances incoming HTTP requests to healthy registered targets.

---

## 📑 Summary

| Resource      | Configuration                         |
| :------------ | :------------------------------------ |
| EC2 Instances | 3 × t2.micro, Apache installed        |
| Load Balancer | Public Application Load Balancer      |
| Target Group  | HTTP (80), Health Check `/index.html` |

---
## 👨‍💻 Author

**Atul Kamble**

- 💼 [LinkedIn](https://www.linkedin.com/in/atuljkamble)
- 🐙 [GitHub](https://github.com/atulkamble)
- 🐦 [X](https://x.com/Atul_Kamble)
- 📷 [Instagram](https://www.instagram.com/atuljkamble)
- 🌐 [Website](https://www.atulkamble.in)

