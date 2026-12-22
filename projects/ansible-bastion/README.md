## Automation with Ansible: Implementing a Bastion Host and CI/CD Pipeline for Server Management


### Introduction
This project focuses on implementing a secure and automated infrastructure management solution using Ansible as a Jump Server (Bastion Host). A Bastion Host acts as an intermediary server that provides controlled access to private network resources, improving security by preventing direct access to internal servers. By deploying Ansible on a Jenkins-Ansible EC2 instance, we automate server configurations and management tasks using playbooks. Additionally, GitHub and Jenkins are integrated to create a CI/CD pipeline, ensuring seamless deployment of infrastructure changes.
This project enhances security, automation, and efficiency, making it an essential practice for managing cloud infrastructure in a DevOps environment.

### Project Objectives
- To set up a Secure Bastion Host using an Ansible Jump Server for controlled access to private servers.
- To automate Server Configurations with Ansible playbooks for web, database, and load balancer servers.
- To integrate CI/CD Pipeline by linking Jenkins and GitHub for automated deployment of Ansible configurations.
- To organize Ansible Inventory to manage different environments like Development, Staging, user application testing (UAT), and Production.
- To test and Validate Automation by running Ansible playbooks to ensure proper server configuration and updates.

### Project Steps
1. Set Up Jenkins-Ansible Server
2. Create and Configure GitHub Repository
3. Integrate Jenkins with GitHub
4. Set Up Ansible Inventory
5. Develop Ansible Playbooks

### Project Implementation

### Step 1: Set Up Jenkins-Ansible Server
This step involves setting up a server that will act as both a Jenkins and Ansible control node. Jenkins is an automation server for CI/CD, while an Ansible Control Node is a machine that runs Ansible to automate remote system management.
- Spin up an Ubuntu Server. Go to AWS Console → EC2 → Launch Instance
- Note the below when launching the instance:
  - Select t2.medium
  - Storage: 30GB (recommended)
  - Configure Security Group:
    - SSH: Port 22 (Your IP only)
    - HTTP: Port 80 (Open to all, required for Jenkins)
    - HTTPS: Port 443 (Open to all)
    - Jenkins: Port 8080 (Your IP only)
      
      
- Assign an Elastic IP (Avoid changing GitHub Webhook IP after restart)
  
- Connect to your Jenkins-Ansible Server via VS Code. Open VS Code
- Go to Extensions (Ctrl + Shift + X), search for "Remote - SSH" the click Install
  
- Open VS Code and press Ctrl + Shift + P (Command Palette). Type "Remote-SSH: Open SSH Configuration File" and select it. Choose the config file to edit (~/.ssh/config on Linux/macOS or C:\Users\YourUser\.ssh\config on Windows).
- Paste the configuration
   ``sh
Host jenkins-ansible
 HostName 192.0.2.10
  User ubuntu
  IdentityFile C:/Users/SURFACE PRO 7PLUS/Downloads/DVops.pem
  ``
  
  When running yours, do not forget to use your own host, host name, user and identity file.
  
- Press Ctrl + Shift + P, search "Remote-SSH: Connect to Host", and select it. Choose "jenkins-ansible" (or whatever name you used in the SSH config). VS Code will open a new SSH session into your server.
  
  
- Connected successfully




- Before installing Jenkins and Ansible, Update the system:
  ```sh
  sudo apt update -y
  ```
- Install Java (Required for Jenkins):
  ```sh
  sudo apt install openjdk-17-jdk -y
  ```
- Check Java version to confirm it was installed properly. Run;
  ```sh
  java -version
  ```
  
  
- To install Jenkins, we need to add the Jenkins repository key and Jenkins repository. Run;
  ```sh
  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
  sudo apt update
  sudo apt install jenkins -y
  ```
  - Update the package list and install Jenkins
  ```sh
  sudo apt update
  sudo apt install jenkins -y
  ```
- Start and enable Jenkins:
  ```sh
  sudo systemctl start jenkins
  sudo systemctl enable jenkins
  ```
- Start and enable Jenkins:
  ```sh
  sudo systemctl status jenkins
  ```
  
  
- Install Ansible:
  ```sh
  sudo apt install ansible -y
  ```
  - To confirm that ansible is installed, run;
  ```sh
  ansible --version
  ```
  

    - Finally, we need to configure our jenkins via browser. Paste your public IP:8080 in your browser in this format
  ```sh
  http://<EC2-Public-IP>:8080
  ```
  
  
- Run the command to get the Jenkins admin password. Once you get the password, copy and paste it on your browser where you are asked Administrator Password
  ```sh
  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
  ```

  - Create your first admin user and you are logged into Jenkins
    
    
  

### Step 2: Create and Configure GitHub Repository
In this step, we'll set up a GitHub repository to store Ansible configurations and playbooks. This will allow us to track changes, collaborate, and integrate with Jenkins for automation.

- Create a GitHub repository `ansible-config-mgt`
  
- Configure Git user details:
  ```sh
  git config --global user.name "Your Name"
  git config --global user.email "user@example.com"
  ```
- After running these commands, verify the configuration. Run;
```sh
git config –list
```


- Clone the Repository to Your Local Machine. On your Jenkins-Ansible Server, navigate to the workspace directory. Run;
  ```sh
  git clone https://github.com/Ogbunugafor-Philip/ansible-config-mgt.git
  ```
  
  
- Change directory to your ansible-config-mgt directory. Run;
  ```sh
  cd ansible-config-mgt
  ```
- Prepare Directory Structure. Inside the ansible-config-mgt repository, we would create two folders’ playbooks and inventory. Ansible works by running playbooks on target servers, which are listed in an inventory file. These two directories help us organize our Ansible automation setup. Run;
  ```sh
  mkdir playbooks inventory
  ```
- Verify That the Folders Were Created. Run the command to check the directory structure;
```sh
ls -R
```
- After setting up the repository structure, commit and push your changes to your github repository. Run; 
  ```sh
  git add .
  git commit -m "Initial commit: Added playbooks and inventory directories"
  git push origin main
  ```

### Step 3: Integrate Jenkins with GitHub
In this step, we will connect Jenkins to our GitHub repository so that Jenkins can automatically trigger builds when changes are pushed to the repository.
- We would first Install Git Plugin in Jenkins. To do that;
  Log in to your Jenkins web interface.
  Click "Manage Jenkins" from the left sidebar
  
  Go to plugins, select available plugins by the left and in the search bar, type "Git 
  Plugin".
  Select "Git Plugin" and click "Install without restart".
  Wait for the installation to complete.

- Let us create a New Jenkins Job for GitHub Integration. In Jenkins, go to the Dashboard and click New Item.
  

- Enter the name Ansible-Jump-Server then select free style project. Scroll down and click ok
  

- Under the source code management, select git
  

- In the source code management UI, under the repository URL, paste your GitHub repository URL
  

- Under branches, add your repo branch. My code resides in the main branch so will select 
  main then click save
  

- Click configure by the left-hand side. For your build trigger, select “GitHub hook trigger for GITSCM polling”. Scroll down and click ok.
  

- Now, lets go to our GitHub repo and make the following changes. On the repo, click on settings
  

- Scroll down under code and automation; select webhooks. Then click add webhook.
  

- In the webhook UI, under the payload URL, paste in your jenkins server IP in the below format shown below, then click add webhook
```sh
http://192.0.2.10:8080/github-webhook/
```


- To test your pipeline, come to jenkins project dashboard, then click play button to build. Under build, you would see your first project is successful.
  

  

### Step 4: Set Up Ansible Inventory
An Ansible inventory file defines the hosts and groups of hosts upon which commands, modules, and tasks in a playbook operate. Since our intention is to execute Linux commands on remote hosts, and ensure that it is the intended configuration on a particular server that occurs. It is important to have a way to organize our hosts in such an Inventory.

- Create an inventory file:
  ```sh
  cd inventory
  touch host.yml
  ```
- We have 3 server (2 webservers and 1 database server) that we want to manage. When managing servers on same VPC, use Private IP but if servers are on different VPC, use Public IP.
Paste the below in your host.yml
```sh
all:
  children:
    webservers:
      hosts:
        webserver01:
          ansible_host: 192.0.2.10
          ansible_user: ubuntu
          ansible_ssh_private_key_file: /home/ubuntu/.ssh/DVops.pem
        webserver02:
          ansible_host: 192.0.2.10
          ansible_user: ubuntu
          ansible_ssh_private_key_file: /home/ubuntu/.ssh/DVops.pem
    dbservers:
      hosts:
        dbserver:
          ansible_host: 192.0.2.10
          ansible_user: ubuntu
          ansible_ssh_private_key_file: /home/ubuntu/.ssh/DVops.pem
```


- Next, we would need to test to see if our host.yml works properly by trying to ping all the servers. Run;
  ```sh
  ansible -i inventory/host.yml all -m ping
  ```
  

### Step 5: Develop Ansible Playbooks
Next, we would develop an Ansible Playbook. An Ansible Playbook is a YAML file that contains a set of tasks that Ansible executes on remote servers. Instead of running individual commands, you define the desired system state, and Ansible ensures that the servers match that state.
Basically, an ansible playbook has this structure;
A basic Ansible playbook has:
   - Hosts: Which servers to run tasks on
   - Become: Whether to use sudo for elevated permissions
   - Tasks: List of operations to perform
   - Conditionals: Optional conditions to control when tasks run

- Create a playbook file:
  ```sh
  cd playbooks
  touch setup.yml
  ```
- Define tasks in `setup.yml`
  Paste the below on your setup.yml file
```sh
---
- name: Setup Web and DB Servers
  hosts: all
  become: yes  
  tasks:
  
    - name: Update package lists
      apt:
        update_cache: yes

    - name: Install Nginx on Web Servers
      apt:
        name: nginx
        state: present
      when: "'webservers' in group_names"

    - name: Install MySQL on DB Server
      apt:
        name: mysql-server
        state: present
      when: "'dbservers' in group_names"
```


What This Playbook Does:
   - Updates the package list on all servers
   - Installs nginx on servers in the webservers group
   - Installs mysql-server on the dbserver


- Run the playbook:
  ```sh
  ansible-playbook -i ~/ansible-config-mgt/inventory/host.yml ~/ansible-config-mgt/playbooks/setup.yml
  ```
  
  
- Our setup.yml playbook ran perfectly well. Now we would ssh into 1 web server and the db server to confirm our installations are actually done.
ssh into one of the web servers. Run; 
```sh
ssh -i ~/.ssh/DVops.pem ubuntu@192.0.2.10
```
- Confirm nginx is installed. Run;
```sh
nginx -v
```


- Next, ssh into the db server and confirm mysql is installed. Run;
```sh
ssh -i ~/.ssh/DVops.pem ubuntu@192.0.2.10
```
- Next, confirm mysql version
```sh
mysql –version
```


### Conclusion
This project successfully implemented secure infrastructure automation using Ansible as a Jump Server (Bastion Host), combined with Jenkins and GitHub for CI/CD-driven deployment.
By setting up an Ansible-based Bastion Host, we ensured controlled and secure access to private servers, preventing unauthorized access while centralizing automation.
Through Jenkins integration, Ansible configurations are automatically deployed whenever updates are pushed to GitHub, ensuring a continuous and seamless deployment pipeline.
   - The Ansible Playbooks effectively automated server provisioning, ensuring that:
      Web servers are properly configured with Nginx 
   - Database servers have MySQL installed and running
   - All servers remain up-to-date and secured
The implementation of GitHub Webhooks further streamlined the process, allowing changes in the repository to trigger automatic deployments without manual intervention.
This project enhances cloud security, operational efficiency, and infrastructure automation, making it a valuable solution for managing cloud environments in a DevOps workflow.


This project enhances cloud security, operational efficiency, and infrastructure automation, making it a valuable solution for managing cloud environments in a DevOps workflow.

