
# Building-a-3-Tier-VPC-Infrastructure-with-a-Public-and-Private-Subnet



## Introduction
In today’s cloud-driven landscape, businesses demand highly secure, reliable, and scalable network environments to host their applications and manage sensitive data. This project focuses on leveraging Amazon Web Services (AWS) to design and implement a Virtual Private Cloud (VPC), providing an isolated and customizable network environment tailored to modern business needs.
The AWS VPC is a foundational service that allows organizations to deploy resources such as servers, databases, and applications in a secure, private network. By carefully designing and configuring the VPC, this project aims to demonstrate how enterprises can achieve optimal performance, enhanced security, and seamless integration with on-premises systems and other cloud resources.

## Statement of the Problem
As cloud infrastructures continue to grow in complexity, many organizations struggle with how to securely separate public-facing applications from sensitive backend systems such as databases. Without proper network segmentation, critical resources remain exposed, increasing the risk of cyberattacks, data breaches, and unauthorized access. Additionally, improperly configured VPC networking often leads to connectivity failures, operational inefficiencies, and limited scalability.
This project addresses these challenges by designing a structured 3-Tier VPC architecture that ensures secure isolation of resources, controlled internet access, and high availability across multiple availability zones, thereby providing a strong foundation for deploying modern cloud applications.

## Objectives
- To establish a secure and scalable networking environment.
- To enable internet connectivity for public resources.
- To segregate network traffic for enhanced security.
- To optimize resource configuration for accessibility and functionality.

## Project Steps

Step 1: Create a VPC

Step 2: Enable DNS Host Name

Step 3: Create Internet Gate Way

Step 4: Attach Internet Gateway to VPC

Step 5: Create Public Subnets

Step 6: Enable auto assign Public IPv4 address

Step 7: Create Route Tables

Step 8: Edit Association to allow Public Subnet access to the Internet

Step 9: Create the Private Subnets (Webserver and Database server)

## Project Implementation

### Step 1: Create a VPC
A Virtual Private Cloud (VPC) is a secure, isolated section of a public cloud where users can deploy resources with complete control over networking. It provides enhanced security, scalability, and control over how resources communicate internally and with the internet.
Our VPC would be created in the us-east-1 region. Resources would be created of two Availability Zones ( Availability Zone 1a and Availability Zone 1b) for high availability.

- Search for VPC in the search bar and click on it
  

 

- Click on create VPC
 


- Fill the VPC creation request
  

 

NOTE: The 10.0.0.0/16 CIDR block for my VPC defines the range of private IP addresses available for use within your Virtual Private Cloud (VPC). This implies that
  - The VPC can accommodate IP addresses from 10.0.0.0 to 10.0.255.255 (65,536 IP addresses)
  - Subnets can be created within this range by further dividing the CIDR block (e.g., 10.0.1.0/24, 10.0.2.0/24, etc.)
    
- Click on create VPC
  

 
### Step 2: Enable DNS Host Name
There are two major reasons why we enable DNS Host Name.

Public DNS Names for EC2 Instances: When you turn on DNS hostnames in your VPC, any instance with a public IP gets a friendly name (like ec2-1-2-3-4.compute.amazonaws.com) instead of just an IP address (like 192.0.2.10).

This makes life easier because:

  - You can use the name instead of the IP to connect to your server (like when you use SSH).
  - If you’re hosting a website or app on the server, people can use this name to access it instead of remembering some random numbers.

Internal DNS Names for Private Resources: For servers inside your VPC (without public IPs), they also get friendly names to talk to each other within the network.

This is super handy because:
  
  - Servers can communicate using these names instead of keeping track of ever-changing IPs.
  - Imagine you have a database and a web server—they can easily find and talk to each other using these names, like calling each other by a nickname instead of a phone number.
    
To enable DNS Host Name,

- On your created VPC dashboard, click on Action and select edit VPC settings
 

- Check the enable DNS hostnames and click on save
 

### Step 3: Create Internet Gate Way
An Internet Gateway is a bridge that allows a private network to connect to the internet, making it possible for devices in the network to access online services.

- Click on Internet Gateway
 


- Click in create Internet Gateway
 


- Select an internet gateway name and click create internet gateway
 
 

### Step 4: Attach Internet Gateway to VPC
- On the newly created Internet Gateway Page, click on action and select attach to VPC
 


- From the available VPCs, select the VPC we just created and click on Attach Internet gateway
 

### Step 5: Create Public Subnets
A public subnet is a subnet in a VPC that has a route to the internet through an internet gateway, allowing direct communication with external networks.
As highlighted in the beginning, our VPC resources  would be created of two Availability Zones ( Availability Zone 1a and Availability Zone 1b) for high availability.

Public Subnet AZ 1
- Click on subnet and select create subnet
 


- Select VPC ID that the subnet would be created in
 



- Enter the subnet settings and click create subnet
  - Subnet Name: Public_Subnet_AZ_1
  - Availability Zone: us-east-1a
  - Subnet CIDR: 10.0.0.0/24
 



Public Subnet AZ 2
- Click on subnet and select create subnet
 


- Select VPC ID that the subnet would be created in
 


- Enter the subnet settings and click create subnet
  - Subnet Name: Public_Subnet_AZ_2
  - Availability Zone: us-east-1b
  - Subnet CIDR: 10.0.1.0/24
    

 
### Step 6: Enable auto assign Public IPv4 address
Enabling auto-assign IPv4 addresses allows instances to automatically receive public IPs for internet access.
- Check the public subnet box, select actions and click edit subnet settings

 

- Check the box of enable auto assign public IPv4 address and click save.
 
 

Do same for the other Public Subnet created


### Step 7: Create Route Tables
A route table is like a map that tells data where to go across a network, defining how traffic is directed between subnets, networks, or devices based on destination IP addresses.
- Go to route table  then click on create route table

 

- Give the route table a name, select the VPC we created and then click create route table
 


Note: The created route table cannot access the internet.
For the route table to be able to access the internet,

- Click on edit route
 

- Add route from anywhere (0.0.0.0/0), then select Internet gateway (the one we just created), then click save changes
 

### Step 8: Edit Association to allow Public Subnet access to the Internet
By default, our Public subnet cannot access the internet, so any resources created on them cannot access the internet. To all internet access on our public subnet,
- Go to subnet association then click on edit subnet association
 


- Select our two created Public Subnet and click on save association
 

### Step 9: Create the Private Subnets (Webserver and Database server)
A private subnet is a segment of a network that is isolated from the internet, allowing resources within it to communicate internally while restricting direct external access for security purposes.
As highlighted in the beginning, our VPC resources  would be created of two Availability Zones ( Availability Zone 1a and Availability Zone 1b) for high availability.

Private Subnet AZ 1 (Webserver and Database)

- Click on subnet and select create subnet
 



- Select VPC ID that the subnet would be created in
 


- Enter the subnet settings and click create subnet
  - Subnet Name: Webserver_Subnet_AZ_1
  - Availability Zone: us-east-1a
  - Subnet CIDR: 10.0.2.0/24
    

 
Database Server AZ 1 Creation

- Click on subnet and select create subnet
 


- Select VPC ID that the subnet would be created in
 


- Enter the subnet settings and click create subnet
  - Subnet Name: Database_Subnet_AZ_1
  - Availability Zone: us-east-1a
  - Subnet CIDR: 10.0.4.0/24
 



Private Subnet AZ 2 (Webserver and Database)

- Click on subnet and select create subnet
 



- Select VPC ID that the subnet would be created in
  

 

- Enter the subnet settings and click create subnet
  - Subnet Name: Webserver_Subnet_AZ_2
  - Availability Zone: us-east-1b
  - Subnet CIDR: 10.0.3.0/24
 


Database Server AZ 2 Creation

- Click on subnet and select create subnet
 



- Select VPC ID that the subnet would be created in
 


- Enter the subnet settings and click create subnet
  - Subnet Name: Database_Subnet_AZ_2
  - Availability Zone: us-east-1b
  - Subnet CIDR: 10.0.5.0/24
 

Any subnets that have not been explicitly associated with any route tables are associated with the main route table

### Conclusion
In conclusion, the outlined steps provide a structured approach to setting up a secure and functional networking environment in the cloud. By creating a Virtual Private Cloud (VPC), enabling DNS hostnames, and configuring public and private subnets, the project ensures both accessibility for public-facing resources and isolation for critical backend components. The integration of an Internet Gateway, route tables, and automated IP assignment enhances connectivity and resource management. This setup establishes a robust foundation for hosting scalable and secure applications, meeting both operational and security requirements.

