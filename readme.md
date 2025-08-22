# ☕ Café Static Website – AWS Challenge Lab

This repository documents the **Challenge Lab: Creating a Static Website for the Café**.  
The project demonstrates how to design and deploy a **static website** on **Amazon S3**, while applying architectural best practices for **data protection, lifecycle management, and disaster recovery (DR).**

---

## 📌 Lab Overview and Objectives

In this lab, I accomplished the following:

- Host a static website using **Amazon S3**.  
- Implement **data protection** with versioning.  
- Define a **lifecycle strategy** for cost optimization.  
- Enable **cross-Region replication** for disaster recovery.  



---

## 📝 Scenario

Frank and Martha, the café owners, want to expand awareness of their business by creating a website. Their daughter Sofía suggests building a **static site** hosted on AWS.  
This lab walks through hosting the site, protecting its data, managing lifecycle costs, and enabling disaster recovery.

![overview](screenshots/overview.jpg)
---

# 🚀 Lab Tasks

## ✅ Task 1: Extracting Files
- Downloaded and extracted lab starter files.  
- Files included:  
  - `index.html`  
  - `images/` folder  

  

---

## ✅ Task 2: Creating an S3 Bucket
- Created an **S3 bucket** in **us-east-1**.  
- Disabled **Block all public access**.  
- Enabled **Static Website Hosting** with `index.html` as the entry point.  

![s3 bucket](screenshots/s3.jpg) 

---

## ✅ Task 3: Uploading Content
- Uploaded `index.html`, CSS, and `images/`.  
- Accessed the static site via the **S3 bucket endpoint**.  

![content](screenshots/content.jpg)  

---

## ✅ Task 4: Bucket Policy for Public Read Access
- Added a **bucket policy** for public read-only access.  
- This automatically allows new uploads to be publicly available.  



---

## ✅ Task 5: Enabling Versioning
- Enabled **Versioning** on the source bucket.  
- Modified `index.html` background colors (`aquamarine → gainsboro`, `orange → cornsilk`).  
- Uploaded new version and confirmed multiple versions exist.  



---

## ✅ Task 6: Lifecycle Policies
- Created **two lifecycle rules**:
  1. Move previous versions to **S3 Standard-IA** after **30 days**.  
  2. **Delete previous versions** after **365 days**.  

![Lifecycle Policies](screenshots/lifecycle.jpg)  

---

## ✅ Task 7: Cross-Region Replication (CRR)
- Created a **destination bucket** in another region with versioning enabled.  
- Configured **CRR** with IAM role `CafeRole`.  
- Verified replication by uploading/deleting new versions of `index.html`.  

![CRR](screenshots/replication.jpg)  

---

# 🏆 Final Grade

At the end of the lab, I submitted and received my grade:  

![grade](screenshots/grade.jpg)

---


## 🔑 Key Architecture Best Practices Applied
- **Data Protection** → Versioning enabled.  
- **Lifecycle Management** → Transition + expiration rules for older versions.  
- **Disaster Recovery (DR)** → Cross-region replication.  

---

## 🎉 Lab Complete
The static website for the café is now live, durable, cost-optimized, and resilient against accidental deletions or outages.
