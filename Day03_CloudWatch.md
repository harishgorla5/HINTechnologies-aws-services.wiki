# Amazon CloudWatch 

## 📘 Part 1: Introduction to Amazon CloudWatch

### What is Amazon CloudWatch?
Amazon CloudWatch is a **monitoring and observability service** designed to collect, monitor, and visualize logs, metrics, and events from AWS resources, on-premises servers, and applications.

### Why Use CloudWatch?
- Monitor performance and resource usage
- Detect anomalies and trigger alerts
- Centralized logging system for troubleshooting
- Dashboard and visual insights

---

## 🔍 Part 2: Core Concepts

### 1. Metrics
- Numerical data about a service
- Examples:
  - CPUUtilization (EC2)
  - RequestCount (API Gateway)
  - FreeStorageSpace (RDS)

### 2. Logs
- Centralized logs from EC2, Lambda, RDS, etc.
- Can be streamed, filtered, and analyzed

### 3. Alarms
- Used to monitor metrics
- Can trigger actions: email, auto-scaling, stop/start instance, SNS

### 4. Dashboards
- Visual representation of metrics
- Custom charts, graphs, text widgets

### 5. Events (Now EventBridge)
- Rule-based event routing
- Can respond to changes in AWS resources

---

## 🧪 Part 3: Use Cases 

- Monitor EC2 instance CPU and memory
- Track Lambda invocations and errors
- Set alarms for disk usage
- Create dashboards for multiple services
- Send alerts to Ops/Dev team via SNS

---

## 🛠️ Part 4: Hands-On Project – Monitor EC2 and Trigger Alarm (40 mins)

### Objective:
Monitor an EC2 instance's CPU utilization and send an email alert if CPU > 70% for 5 mins.

### Steps:

#### 1. Launch an EC2 Instance
- Use Amazon Linux 2 or Ubuntu

#### 2. Install CloudWatch Agent (Optional)
```bash
sudo yum install amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

#### 3. Create IAM Role for EC2
- Attach `CloudWatchAgentServerPolicy`
- Attach IAM Role to EC2 instance

#### 4. Configure Metric Collection
- Use default metrics or enhanced metrics via agent

#### 5. Create Alarm
- Go to CloudWatch → Alarms → Create Alarm
- Select EC2 Metric: CPUUtilization
- Condition: > 70% for 5 minutes
- Action: Send to SNS Topic (Create a topic if needed)

#### 6. Subscribe to SNS Topic
- Email subscription
- Confirm subscription from inbox

#### 7. Test the Alarm
- Stress test the instance to simulate CPU load (for demo only)

---

## 🔐 Part 5: Security and Access 

### IAM Roles and Policies
- Use least privilege principle
- `CloudWatchReadOnlyAccess` for view-only users
- Use service-linked roles for ECS, Lambda, etc.

### Log Retention and Encryption
- Set custom retention periods
- Encrypt logs using KMS

---

## 📊 Part 6: CloudWatch Dashboards 

- Create a Dashboard
- Add widgets:
  - Line charts for CPU, memory
  - Text widgets for documentation
  - Combine metrics from EC2, RDS, Lambda

---

## 📥 Part 7: Log Insights and Advanced Features

### CloudWatch Logs Insights
- Query logs using SQL-like syntax
```sql
fields @timestamp, @message
| filter @message like /error/
| sort @timestamp desc
| limit 20
```

### Contributor Insights
- Analyze high-traffic contributors
- Helps with DDoS detection or API spikes

### Anomaly Detection
- Detect out-of-pattern metrics
- Add machine learning-based alarms

---

## 💰 Part 8: Pricing Overview

- Metrics: Free for basic; detailed metrics billed
- Logs:
  - $0.50/GB ingestion
  - $0.03/GB archived storage
- Dashboards: Free for up to 3 dashboards

---



