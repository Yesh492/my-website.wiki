
---

# **✅ Page 3: AWS EC2 Deployment**
📌 **Title:** `AWS EC2 Deployment`
```markdown
# ☁️ AWS EC2 Deployment

## 🔹 1️⃣ Upload Website Files to EC2
```bash
scp -i your-key.pem -r * ubuntu@your-ec2-public-ip:/var/www/html/
🔹 2️⃣ Restart Nginx
sudo systemctl restart nginx

🔗 Access the Website:
http://your-ec2-public-ip
