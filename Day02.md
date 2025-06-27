# Amazon CloudFront –

## Part 1: Introduction to Amazon CloudFront (10 mins)

### What is Amazon CloudFront?
Amazon CloudFront is a **global Content Delivery Network (CDN)** service that securely delivers data, videos, applications, and APIs to customers worldwide with low latency and high transfer speeds.

### Why Use CloudFront?
- Reduces **latency** by caching content closer to users (via edge locations)
- Improves **performance** and **user experience**
- Reduces **load** on origin servers
- Provides **security features** like AWS Shield, WAF, and SSL/TLS
- Scales automatically with demand

---

## Part 2: Core Concepts (20 mins)

### 1. Edge Locations
- CloudFront uses a network of **over 450 globally distributed edge locations**
- When a user makes a request, it's routed to the nearest edge location
- If the content is cached there (a cache hit), it is delivered instantly
- If not (a cache miss), CloudFront fetches it from the **origin server** and caches it

### 2. Origin
- The source of the content served by CloudFront
- Can be:
  - S3 Bucket
  - EC2 instance
  - Elastic Load Balancer (ELB)
  - Custom HTTP server (even outside AWS)

### 3. Distribution
- A **distribution** is a collection of settings used to deliver content
- Types:
  - **Web**: Standard delivery for websites, APIs, etc.
  - **RTMP**: For Adobe Media Server (deprecated/legacy)

### 4. Cache Behavior
- Controls how CloudFront behaves based on request paths
- Configure settings like:
  - Path pattern matching (e.g., `/images/*`)
  - Allowed HTTP methods (GET, POST, etc.)
  - TTL values
  - Compression

### 5. TTL (Time to Live)
- Determines how long an object is cached at edge locations
- Configurable per cache behavior
- Lower TTL = more frequent origin access
- Higher TTL = better cache hit ratio

### 6. Invalidation
- Used to manually remove cached content before TTL expires
- Example: After updating `index.html`, invalidate it to serve the latest version
- First 1,000 invalidations per month are free

---

## Part 3: Use Cases (10 mins)

- **Accelerate Static Websites**: Using S3 + CloudFront for HTML/CSS/JS delivery
- **Media Streaming**: Deliver videos, audio at scale
- **Secure App Delivery**: Protect with AWS Shield/WAF + HTTPS
- **API Acceleration**: Reduce API response latency
- **Software Distribution**: Installers, patches, app downloads

---

## Part 4: Real-Time Project – Accelerate S3-hosted Website (40 mins)

### Objective:
Use CloudFront to accelerate and secure an S3-hosted static website.

### Prerequisites:
- S3 Bucket with static website hosting enabled
- HTML files (e.g., `index.html`, `error.html`)

### Steps:

#### 1. Create S3 Bucket
- Enable **Static Website Hosting**
- Upload `index.html` and `error.html`

#### 2. Test S3 Website URL
- Visit: `http://<bucket-name>.s3-website-<region>.amazonaws.com`

#### 3. Create CloudFront Distribution
- Go to CloudFront → Create Distribution
- **Origin domain**: Paste S3 static website endpoint (not the bucket ARN)
- Leave settings as default (adjust as needed):
  - Viewer Protocol Policy: Redirect HTTP to HTTPS
  - Default Root Object: `index.html`

#### 4. Wait for Distribution to Deploy
- Takes ~5–10 minutes
- After that, CloudFront URL becomes active: `https://<dist-id>.cloudfront.net`

#### 5. Make S3 Bucket Private (Optional)
- Block public access to bucket
- Use **Origin Access Control (OAC)** to allow CloudFront-only access

#### 6. (Optional) Add Custom Domain with SSL
- Use Route 53 to point domain to CloudFront
- Request certificate in AWS Certificate Manager (ACM)

#### 7. Invalidate Cache (When Required)
- Go to CloudFront → Distribution → Invalidation
- Enter path: `/index.html`

---

## Part 5: Security Features (10 mins)

### 1. Origin Access Control (OAC)
- Ensures CloudFront is the **only** service that can access the S3 content
- More secure than public access or legacy OAI (Origin Access Identity)

### 2. HTTPS Support
- Enforce HTTPS for secure content delivery
- Supports custom SSL certificates via AWS ACM

### 3. Geo-Restriction
- Block content delivery to specific countries

### 4. AWS WAF Integration
- Protect against common threats like SQL injection, XSS
- Block bots or restrict IP ranges

---

## Part 6: Monitoring and Logging (10 mins)

### CloudFront Logs
- Enable access logs and store them in S3
- Capture requests for analysis and troubleshooting

### CloudWatch Metrics
- Monitor:
  - Cache hit/miss ratio
  - 4xx and 5xx errors
  - Data transfer out
- Set alarms for anomalies (e.g., high error rates)

---

## Part 7: Pricing Overview (5 mins)

### You Pay For:
- **Data transfer out to internet** (region-based rates)
- **HTTP/HTTPS requests**
- **Invalidation requests** (first 1,000 free/month)

### Tips:
- Use **compression** to reduce transfer cost
- Optimize TTL settings to balance freshness vs. cost

---

## Part 8: Q&A and Wrap-up (10 mins)

- Recap key features
- Discuss how CloudFront fits with S3, EC2, API Gateway, etc.
- Answer questions
- Offer bonus tasks:
  - Integrate CloudFront with custom domain
  - Add WAF protection
  - Analyze logs in Athena

---

**End of Session**
