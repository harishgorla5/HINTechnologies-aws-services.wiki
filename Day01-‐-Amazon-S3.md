# Amazon S3 – 

## Part 1: Introduction to Amazon S3 (15 mins)

### What is Amazon S3?
Amazon Simple Storage Service (S3) is an object storage service that offers industry-leading scalability, data availability, security, and performance.

### Key Features:
- **Object Storage**: Store files as objects (data + metadata)
- **Unlimited Scalability**: Store any amount of data
- **Durability**: 99.999999999% (11 9s)
- **High Availability**
- **Low-Cost Storage Classes**

### Common Use Cases:
- Static website hosting
- Backups and disaster recovery
- Application asset storage
- Data lake and big data analytics

---

## Part 2: Core Concepts (25 mins)

### 1. Buckets and Objects
- **Bucket**: A container for storing objects. Globally unique name required.
- **Object**: The actual file + metadata stored in the bucket.

### 2. Key, Value, Metadata
- **Key**: Unique identifier for each object
- **Value**: Actual file content
- **Metadata**: Info such as content-type, date, etc.

### 3. Versioning
- Stores multiple versions of an object
- Protects against accidental deletes/overwrites

### 4. Storage Classes
| Class | Use Case | Durability | Cost |
|-------|----------|------------|------|
| Standard | Frequently accessed data | 11 9s | High |
| Intelligent-Tiering | Unknown access patterns | 11 9s | Adaptive |
| Infrequent Access | Rarely accessed | 11 9s | Lower |
| Glacier | Archives | 11 9s | Very Low |
| Glacier Deep Archive | Long-term archives | 11 9s | Lowest |

### 5. Permissions
- **Bucket Policy**: JSON-based policy applied to bucket
- **IAM Policy**: Permissions for IAM users/roles
- **ACLs**: Legacy object-level permissions

### 6. Encryption
- **SSE-S3**: Server-side encryption with S3 managed keys
- **SSE-KMS**: Encryption using AWS KMS
- **SSE-C**: Customer-provided encryption keys

---

## Part 3: Hands-On S3 Basics (20 mins)

### Step-by-Step:
1. Go to AWS Console → S3
2. Click **Create Bucket**
   - Name: `my-cafe-storage`
   - Region: Closest to you
   - Disable "Block All Public Access" (for testing only)
3. Upload sample files: `menu.jpg`, `report.pdf`
4. Enable Versioning:
   - Bucket → Properties → Versioning → Enable
5. Apply Bucket Policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-cafe-storage/*"
    }
  ]
}
```

---

## Part 4: Real-Time Project – Host Static Website (50 mins)

### Objective:
Host a basic HTML website using Amazon S3.

### Files:
- `index.html`
```html
<html>
<head><title>Cafe Home</title></head>
<body><h1>Welcome to Mr. Hungry Bird Cafe!</h1></body>
</html>
```
- `error.html`
```html
<html><body><h2>404 - Page not found</h2></body></html>
```

### Steps:
1. **Create Bucket**: `mr-hungrybird-cafe`
   - Disable "Block all public access"
2. **Upload** `index.html` and `error.html`
3. Go to **Properties → Static Website Hosting**
   - Enable
   - Index Document: `index.html`
   - Error Document: `error.html`
4. **Add Bucket Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mr-hungrybird-cafe/*"
    }
  ]
}
```
5. **Test Website**:
   - Copy public S3 website URL from static website hosting section
   - Open in browser

---

## Part 5: Best Practices and Security (10 mins)

### Security
- **Block public access** unless necessary
- Use **IAM roles** over access keys
- Enable **MFA Delete** for critical buckets

### Monitoring
- Enable **Server Access Logs**
- Use **CloudWatch** for alerts

### Cost Optimization
- Use **Lifecycle Rules** to transition data
- Prefer **Intelligent-Tiering** or Glacier for backups

---

## Part 6: Q&A and Wrap-up (10 mins)

- Clarify doubts
- Discuss real-world use cases
- Optional extensions:
  - Add CloudFront for CDN
  - Use Route 53 to map a custom domain
  - Trigger AWS Lambda on file upload for automation
