# 🔧 Setup & Installation

## 🚀 Pre-requisites
Before proceeding, ensure you have:
- **AWS Account** with EC2 and S3 access.
- **SSH key pair** to connect to EC2.
- **Git installed** (for cloning the repository).

---

## 🔹 1️⃣ Launch EC2 Instance
1. **Go to AWS EC2 Console** → Click **Launch Instance**.
2. Select **Ubuntu 22.04 LTS (Free Tier Eligible)**.
3. Choose **t2.micro** instance type.
4. **Configure Security Group**:
   - Allow **SSH (Port 22)** → Source: **My IP**.
   - Allow **HTTP (Port 80)** → Source: **Anywhere (0.0.0.0/0)**.
5. **Click Launch** and download your SSH Key (`.pem` file).

---

## 🔹 2️⃣ Connect to EC2 via SSH
```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip

🔹 3️⃣ Install Required Software
sudo apt update -y
sudo apt install nginx docker.io -y
sudo systemctl start nginx
sudo systemctl enable nginx

✅ Next Step: Proceed to AWS EC2 Deployment

---

