
---

# **✅ Page 6: Special Issues**
📌 **Title:** `Special Issues`
```markdown
# 🔎 Special Issues

## **1️⃣ Special Issue 1: Instance Shutdown & Data Loss**
### **📌 Problem:**
- When an EC2 instance **stops or terminates**, all data is **lost**.
- We need a way to "freeze" the instance.

### **📌 Solution: Create an AMI & Restore**
1. **Create an AMI (Amazon Machine Image)**:
```bash
aws ec2 create-image --instance-id i-1234567890abcdef0 --name "MyServerBackup"

aws ec2 run-instances --image-id ami-xxxxxxxxxxxxxxxxx --instance-type t2.micro


📌 Cost Analysis:
AMIs incur storage charges based on their size.

2️⃣ Special Issue 2: Reboot & IP Address Changes

📌 Problem:
EC2 instances get a new public IP every reboot.
📌 Solution: Use Elastic IP

1.)Allocate an Elastic IP:
aws ec2 allocate-address

2.)Associate it with EC2:
aws ec2 associate-address --instance-id i-1234567890abcdef0 --public-ip 18.206.98.123

