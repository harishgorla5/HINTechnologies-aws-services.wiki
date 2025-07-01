# Elastic IP (EIP) – 

## 🌐 Part 1: Introduction to Elastic IP (10 mins)

### What is an Elastic IP Address?
An **Elastic IP address** is a **static, public IPv4 address** provided by AWS. It is associated with your AWS account and can be dynamically mapped to any instance in a VPC.

### Why Use Elastic IPs?
- Retain a consistent IP address across instance stops/restarts
- Remap IPs instantly to another instance during failure
- Useful for hosting websites, APIs, VPNs, etc.

### Key Characteristics:
- One EIP per instance is free (as long as it's attached)
- Unattached EIPs are **charged hourly**
- IPv6 doesn't require EIPs (IPv6 is always static)

---

## 📦 Part 2: Concepts & Components (10 mins)

### Public vs Private IP
| IP Type     | Description                        | Changes on Restart? |
|-------------|------------------------------------|----------------------|
| Private IP  | Internal to VPC                    | No                   |
| Public IP   | Assigned by AWS (dynamic)          | Yes                  |
| Elastic IP  | Static IP you control              | No                   |

### Allocation & Association
- **Allocate**: Reserve a new EIP from AWS
- **Associate**: Link it to an instance or a network interface

### Re-association
- You can re-assign an EIP to another instance in the same region at any time (for high availability/failover)

---

## 🛠️ Part 3: Hands-On Lab – Attach EIP to EC2 (25 mins)

### Objective:
Assign an Elastic IP to an EC2 instance running a web application.

### Steps:

#### 1. Launch EC2 Instance
- Amazon Linux 2, t2.micro
- Enable HTTP in Security Group
- Install Apache/Nginx:
```bash
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

#### 2. Allocate an Elastic IP
- Go to EC2 → Elastic IPs → Allocate
- Choose Amazon pool

#### 3. Associate EIP with EC2 Instance
- Select the EIP → Associate
- Choose instance or its network interface

#### 4. Test Access
- Open browser → `http://<your-eip>` → Should load Apache default page

#### 5. (Optional) Disassociate and Re-associate
- Test moving the EIP to another instance

---

## 🔐 Part 4: Security & IAM (5 mins)

### Security Groups
- Ensure ports (e.g., 80, 443) are open for public access

### IAM Policies
- Permissions required:
```json
"ec2:AllocateAddress",
"ec2:AssociateAddress",
"ec2:ReleaseAddress",
"ec2:DescribeAddresses"
```

---

## 📈 Part 5: Billing and Best Practices (5 mins)

### Pricing Notes:
- First EIP attached to a running instance: **Free**
- Additional EIPs or unattached ones: **Charged hourly**

### Best Practices:
- Don’t hoard EIPs (AWS limits default to 5 per region)
- Release unused EIPs
- Consider using Route 53 + Elastic Load Balancer (ELB) instead

---

## 🧠 Part 6: Common Use Cases (5 mins)

- Static IP for customer firewall whitelisting
- Hosting static sites, VPNs, jump boxes
- High availability with IP failover
- Migrate applications between instances seamlessly

---

## ❓ Part 7: Q&A and Wrap-up (5 mins)

- Review public vs Elastic IP behavior
- Discuss security concerns
- Demo how EIPs help in disaster recovery

---

**End of Session**
