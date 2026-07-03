# Python Application Deployment on AWS EC2

# Project Introduction

This project demonstrates the deployment of a Python web application on an AWS EC2 instance using the Apache HTTP Server. The main goal of this project is to understand cloud computing, server management, web hosting, and application deployment in a real-world environment.

In this project, an Amazon Linux EC2 server was launched on AWS Cloud. After launching the server, Apache HTTPD web server and Python environment were installed and configured. The Python application was successfully deployed and accessed through the public IP address of the EC2 instance.

# Technologies Used
 | Technology     | Purpose              |
| -------------- | -------------------- |
| AWS EC2        | Cloud Server Hosting |
| Amazon Linux   | Operating System     |
| Apache HTTPD   | Web Server           |
| Python         | Backend Application  |
| HTML/CSS       | Frontend Design      |
| VS Code        | Code Editor          |
| SSH            | Remote Server Access |
| Git (Optional) | Version Control      |

# Tools Used
AWS Management Console
EC2 Instance
Apache HTTPD Server
Python 3
pip Package Manager
SSH Terminal / PuTTY
VS Code
GitHub (Optional)

# Architecture Diagram
![alt text](<architecture diagram.png>)

# Project steps.

## Step:1 Instance Launch
![alt text](<loounch instance.png>)

## Step:2 connect Instance
Go to your tarminal and connect the server.
sudo yum update use this command and update your server
![alt text](<connect server.png>)

## Step:3 Install Python-PIP
Sudo yum install pyhton3 -y
Sudo yum install pip -y 
Use this command and installtion the phython application and pip
in check the version
![alt text](<install pip-python.png>)

## Step:4 Install Git
Sudo yum install git -y
Install the git.
![alt text](<install git.png>)

## Step:5 Clone Git
sudo git clone https://github.com/iamtruptimane/pythonapp.git
![alt text](<clone git.png>)

## Step:6 Install Myenv
Go to python directory and user the command "sudo python3 -m venv myenv" and installing myenv
in source myenv/bin/actived.
![alt text](<install myenv -actiive.png>)

## Step:7 Requirment.txt
Go to python directory and use thid command "sudo pip install -r requirements.txt"
and run the app.py file
![alt text](<requirment pip.png>)

## Step:8 Add Port no
Go to user instance id and open sequrity group and add  5000  allowing in port no
![alt text](<port no add.png>)

## Step:9 Access Application
Open croam and turn on incognito mode and copy your server public id and port number
http://3.238.163.69:5000/
so access succussfully your application.
![alt text](access.png)

## Project Sammary
This project successfully demonstrates the deployment of a Python web application on an AWS EC2 cloud server using Apache HTTPD web server. The project provides practical knowledge of cloud computing, Linux server management, and web application hosting.
