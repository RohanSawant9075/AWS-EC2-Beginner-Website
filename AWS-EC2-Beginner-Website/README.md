# AWS EC2 Beginner Website Hosting Project

## Student Details
- **Name:** Rohan Sawant
- **Batch:** Final Year – Batch 2027

## Project Name
**Simple Static Website Hosting Using AWS EC2 and Apache**

## Project Description
This beginner-friendly project demonstrates how to launch an Amazon EC2 virtual machine, configure a Security Group, connect to the Linux server using PuTTY over SSH, install the Apache web server, and host a simple HTML website that can be opened through the EC2 public IPv4 address.

## AWS Services and Tools Used
- Amazon EC2
- EC2 Security Groups
- Amazon Linux 2023
- Apache HTTP Server
- PuTTY / PuTTYgen
- Git and GitHub

## Project Files
- `index.html` — the website hosted on the EC2 instance.
- `deployment-commands.txt` — commands used to install and start Apache.
- `screenshots/` — add screenshots of your AWS setup and working website here.

## Deployment Steps

### 1. Launch an EC2 instance
- Select your required AWS Region.
- Choose Amazon Linux 2023.
- Choose an eligible instance type, such as `t3.micro` if available for your account.
- Create or select a key pair.
- Enable a public IPv4 address.

### 2. Configure the Security Group
Add these inbound rules:
- SSH, TCP port 22, source: **My IP**.
- HTTP, TCP port 80, source: `0.0.0.0/0` (needed so visitors can open the public website).

Only open ports that your project needs. Do not expose SSH to the whole internet.

### 3. Connect using PuTTY
Convert the downloaded `.pem` key to `.ppk` using PuTTYgen. In PuTTY, connect to `ec2-user@YOUR_PUBLIC_IP` on port `22` and select the `.ppk` key under SSH authentication.

### 4. Install and start Apache
Run the commands in `deployment-commands.txt` in the EC2 terminal.

### 5. Upload the website file
Copy `index.html` to the EC2 instance's `/var/www/html/` directory. For example, from the EC2 terminal, if the file is already on the instance:
```bash
sudo cp index.html /var/www/html/index.html
```
You can transfer the file from your computer using a file-transfer method such as WinSCP, or create it directly on the server.

### 6. Open the website
In a browser, visit:
`http://YOUR_PUBLIC_IP`

Replace `YOUR_PUBLIC_IP` with the instance's current public IPv4 address.

## GitHub Submission
Create a **public** GitHub repository named `AWS-EC2-Beginner-Website`, then upload these project files. Your repository link will look like:
`https://github.com/YOUR-GITHUB-USERNAME/AWS-EC2-Beginner-Website`

Copy the actual repository URL from your browser and submit that URL in your Google Form.

## Important Security Notes
- Never upload `.pem` or `.ppk` private keys, passwords, AWS access keys, or tokens to GitHub.
- Do not include your AWS account ID or other private account information in screenshots.
- Stop or terminate the EC2 instance when you are finished if you do not need it running. Check current AWS pricing and billing before using resources.
- The public website is accessible to anyone while HTTP port 80 is open and the instance is running.

## Project Outcome
A simple HTML website is hosted on an Amazon EC2 Linux server using Apache and is accessible through the instance's public IPv4 address.
