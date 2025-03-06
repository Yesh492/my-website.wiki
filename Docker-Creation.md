
---

# **✅ Page 4: Docker Creation**
📌 **Title:** `Docker Creation`
```markdown
# 🐳 Docker Creation & Deployment

## 🔹 1️⃣ Create a Dockerfile
```dockerfile
# Use official Nginx image
FROM nginx:alpine

# Set working directory
WORKDIR /usr/share/nginx/html

# Remove default Nginx files
RUN rm -rf ./*

# Copy all website files into Nginx's default root directory
COPY . .

# Ensure correct permissions for serving files
RUN chmod -R 755 /usr/share/nginx/html

# Expose port 80 for web traffic
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

🔹 2️⃣ Build & Run Docker Container

docker build -t my-website .
docker run -d -p 80:80 --restart always --name my-website-container my-website