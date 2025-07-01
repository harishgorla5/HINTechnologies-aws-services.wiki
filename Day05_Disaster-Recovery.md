# Elastic IP – Disaster Recovery 

## 🔁 Disaster Recovery with Elastic IPs – Demo Scenario

### 🧩 Goal:
Ensure that your web application is still accessible even if one EC2 instance fails — by quickly remapping the Elastic IP to a backup EC2 instance.

---

## 🛠️ Step-by-Step Demo

### ✅ Step 1: Launch Two EC2 Instances
- Launch **Instance A (Primary)** and **Instance B (Backup)**
- Use **Amazon Linux 2**, `t2.micro`, in the same VPC and subnet
- Allow inbound **HTTP (port 80)** in the Security Group

---

### ✅ Step 2: Install Apache Web Server
SSH into **both instances** and run:

```bash
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

Create a custom `index.html` to identify each server:

**On Instance A:**
```bash
echo "This is PRIMARY EC2 Instance" | sudo tee /var/www/html/index.html
```

**On Instance B:**
```bash
echo "This is BACKUP EC2 Instance" | sudo tee /var/www/html/index.html
```

---

### ✅ Step 3: Allocate and Associate an Elastic IP
- Go to **EC2 Dashboard > Elastic IPs > Allocate Elastic IP**
- Associate it with **Instance A**

Now open a browser:  
➡ `http://<Elastic-IP>`  
You should see:  
**“This is PRIMARY EC2 Instance”**

---

### 🚨 Step 4: Simulate a Failure
- Stop **Instance A** (simulate crash or failure)

Your application is now **down** if you rely on the public IP.

---

### 🔄 Step 5: Re-Associate EIP to Backup Instance
- Go to **Elastic IPs** → Select the EIP → **Actions > Associate Elastic IP**
- Choose **Instance B**

Now open the browser again:  
➡ `http://<Elastic-IP>`  
You should see:  
**“This is BACKUP EC2 Instance”**

**✅ Application is back online without changing DNS or endpoint!**

---

## 💡 Summary: How EIP Helps in Disaster Recovery

| Feature                    | Benefit                                  |
|----------------------------|-------------------------------------------|
| Static IP                  | Same public IP is retained across failures |
| Instant re-mapping         | No DNS propagation delay                 |
| Manual or automated switch | Can script or use Lambda for auto-switch |
| Simplifies high availability | No need for Load Balancer in small setups |

---

**End of Demo**
