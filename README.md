📦 Node.js Application Deployment using Ansible on AWS EC2 (Ubuntu)

This project demonstrates how to automate the deployment of a Node.js application on an AWS EC2 Ubuntu server using Ansible.
It includes automated installation of Node.js, cloning a GitHub repository, installing dependencies, and starting the application.

🚀 Features

1. SSH into AWS EC2 using Ansible

2. Install required packages (Git, Curl, CA certificates, GPG)

3. Add NodeSource repository

4. Install Node.js (with npm)

5. Clone a Node.js application from GitHub

6. Install npm dependencies

7. Start the Node.js application in the background

8. Verify that the Node.js process is running

📁 Project Structure
ansible/
│── ansible.yml          # Main Ansible Playbook
│── inventory            # Inventory file with EC2 server details
│── README.md            # Documentation

🔧 Requirements

1. Before running this project, ensure:

2. Local Machine

3. Linux/Ubuntu or WSL installed

4. Ansible installed

5. sudo apt install ansible -y

AWS

1. An Ubuntu EC2 instance running

2. Security Group inbound rules allowing:

3. Port 22 (SSH)

4. Port 3000 (Node.js app)

5. EC2 key pair (.pem file)

📝 Inventory File

* Create an inventory file:

* [ec2_server]
  <EC2_PUBLIC_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/AWS-key.pem ansible_ssh_common_args='-o StrictHostKeyChecking=no'


Replace:

* <EC2_PUBLIC_IP> → Your EC2 public IP

* ~/AWS-key.pem → Path to your .pem file

▶️ Running the Playbook

* To deploy the application, run:

ansible-playbook -i inventory ansible.yml

📜 Playbook Overview (ansible.yml)

* The playbook performs:

1. Updates apt cache

2.Installs required dependencies

3.Adds NodeSource GPG key

4. Adds Node.js 16.x repository

5. Installs Node.js

6. Clones the application repository

7. Installs npm packages

8. Starts the application via nohup

9. Verifies Node.js process is running

