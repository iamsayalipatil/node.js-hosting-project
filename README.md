# Hosting a Node.js Application on Amazon EC2
## Introduction


This project shows how to put a Node.js app online using an AWS EC2 instance. Node.js is a fast and lightweight tool for building web apps, and EC2 gives you a flexible cloud server to run them. The steps include starting an EC2 server, installing Node.js and npm, adding your app files, running the app, and using a tool called PM2 to keep the app running all the time. This setup makes sure your app can be opened in a web browser and keeps working even if the server restarts.

## Prerequisites

Before you begin, ensure you have the following:

* An AWS account with the necessary permissions to create and manage EC2 instances.

* A key pair file (.pem), which is used to securely connect to your EC2 instance.

* A Security Group set up with the following rules:

    1] Port 22 (SSH): Allows you to remotely access the server.

    2] Port 3000 (or your app’s port): Allows users to access your Node.js application from a browser.

* Required tools installed on your local computer:

  1] An SSH client such as Git Bash (used to connect to the EC2 server).

### Steps

  Step 1: Launch Instance and Establishing a secure connection to your EC2 instance
  
1] Launch an EC2 Instance

    *  Navigate to the EC2 dashboard and click "Launch Instance".

    *  Configure instance details.

    *  Configure Security Group.

    *  And Launch EC2 Instance (Linux)

 <p><img src="create instance.png" alt="Instance"></p>

  2] Use this SSH command to establish a connection

 <p><img src="take ssh.png" alt="Instance"></p>

  3] Type or paste the command into the Git Bash shell


 <p><img src="ssh connect.png" alt="Instance"></p>

 Step 2: Update Packages and install Node.js
 
 1] Update Packages and install Node

Update- sudo yum update

 <p><img src="update.png" alt="Instance"></p>

Install node.js- sudo yum install nodejs -y


 <p><img src="install node.png" alt="Instance"></p>

 Install npm- sudo yum install npm -y

  <p><img src="install npm.png" alt="Instance"></p>

Step 3: Upload or Clone your Application

Install git- sudo yum install git

  <p><img src="git install.png" alt="Instance"></p>

Clone the Application- git clone < git URL > 

 <p><img src="git clone.png" alt="Instance"></p>

Change your current directory to the node-app folder- cd node-app

 <p><img src="ls cd.png" alt="Instance"></p>

Step 4: Install Dependancies

Install npm- sudo npm install
Run the application- sudo npm start app.js

 <p><img src="npm install start app.js.png" alt="Instance"></p>

Step 5: Keep app Running (PM2)

Set up/install PM2 to keep Node.js applications running in the background.- sudo npm install -g pm2

 <p><img src="pm2 install.png" alt="Instance"></p>

Run the Application- sudo pm2 start app.js

 <p><img src="last.png" alt="Instance"></p>

 Step 6: Deployed the nodejs application

 <p><img src="final node op.png" alt="Instance"></p

 ## Summary


 This project demonstrates how to configure a Node.js runtime environment on an AWS EC2 instance, deploy a Node.js application, and manage it using PM2. This setup ensures your app is accessible online and stays running even after the server restarts.









