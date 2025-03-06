## Why Use Docker?

Docker packages the application with its dependencies to eliminate environmental inconsistencies.

## Creating a Dockerfile
A Dockerfile specifies how to build the container.

Dockerfile for NGINX-based Deployment

### Use an official NGINX image as the base
FROM nginx:alpine

### Copy website files to the NGINX default directory
COPY . /usr/share/nginx/html

### Expose port 80 for web traffic
EXPOSE 80

### Start NGINX server
CMD ["nginx", "-g", "daemon off;"]

## Building and Running the Docker Container
* Build the Image:
docker build -t my-website .
* Run the Container:
docker run -p 8080:80 my-website
* Stopping the Container:
docker ps  
docker stop <container_id>

# DEPLOYMENT WITH DOCKER IN EC2

## COMMANDS
### Connect to Your Amazon Linux EC2 Instance

ssh -i my-website-key.pem ec2-user@your-ec2-public-ip


### Install Docker on Amazon Linux

sudo yum update -y
sudo yum install docker -y


### After installation, start the Docker service:

sudo systemctl start docker
sudo systemctl enable docker


### Check if Docker is running:

sudo systemctl status docker


### Build the Docker Image

docker build -t my-website .


### Run the Docker Container

docker run -d -p 80:80 --restart always --name my-website-container my-website


### We can access our website at:

http://54.84.111.142

## SCREENSHOTS
![image](https://github.com/user-attachments/assets/2ff88c48-a7b2-4223-b1f9-9e275b30e87a)

<img width="1470" alt="Screenshot 2025-03-06 at 12 49 06 AM" src="https://github.com/user-attachments/assets/200e9d8c-1c5f-4df1-be38-1beb7ae50468" />

![image](https://github.com/user-attachments/assets/3910415f-5ad0-4d7c-9f23-a0837a32aea7)
![image](https://github.com/user-attachments/assets/698e4b12-8401-4849-a996-78fa7849895e)
![image](https://github.com/user-attachments/assets/d7acbfe7-b8ac-443e-8e41-586e20abdc4d)


