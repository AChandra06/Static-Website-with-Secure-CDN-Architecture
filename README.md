# Static-Website-with-Secure-CDN-Architecture

A serverless static website deployed using **Amazon S3** and **Amazon CloudFront**, delivering secure (HTTPS), scalable, and low-latency global content.

---

## Overview

This project demonstrates hosting a static website on S3 and distributing it globally via CloudFront CDN. It highlights performance optimization, secure delivery, and real-world debugging of an S3 **404 NoSuchKey** error.

---

## Architecture

```
User → CloudFront (CDN) → S3 Bucket → Static Files
```

* **CloudFront**: Caches content at edge locations for fast delivery
* **S3**: Hosts static website files (HTML, CSS, JS)

---

## Tech Stack

* Amazon S3 (Static Website Hosting)
* Amazon CloudFront (CDN)
* HTTPS
* Bucket Policies
* CDN Caching

---

## Key Features

* Serverless architecture
* Global content delivery (CDN)
* HTTPS enforcement
* Reduced latency via caching
* Real-world AWS debugging

---

## Implementation Steps

1. Create S3 bucket and disable block public access
2. Enable static hosting (`index.html`, `error.html`)
3. Upload files to **root directory**
4. Add bucket policy for public read access
5. Create CloudFront distribution (origin: S3)
6. Enable HTTPS (redirect HTTP → HTTPS)
7. Configure caching (default policies)
8. Access website via CloudFront URL

---

## Debugging (404 NoSuchKey)

**Issue:** CloudFront returned `404 NoSuchKey`
**Cause:** Files uploaded inside a folder instead of root

```
Incorrect: /website/index.html  
Correct:   /index.html
```

**Fix:**

* Move files to root
* Invalidate CloudFront cache

---

## Performance & Security

* Low latency via edge locations
* High availability & scalability
* HTTPS-secured delivery
* Reduced origin load

---

## Future Improvements

* Add AWS WAF
* Use custom domain (Route 53)
* Implement CI/CD pipeline
* Enable Origin Access Control (OAC)

---

## Author

**Anushka Chandra**
Cloud / DevOps Enthusiast

---
