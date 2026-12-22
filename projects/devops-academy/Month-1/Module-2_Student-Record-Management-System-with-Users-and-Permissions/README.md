# Student-Record-Management-System-with-Users-and-Permissions

## Introduction
This project models how a real secondary school safeguards academic data on a Linux server. You’ll build a small, file-based Student Record Management System with an official records/ repository containing student_list.txt, grades.txt, and attendance.txt, and secure it using Unix users, groups, and permissions.
Operationally, three roles drive the workflow: the teacher maintains the class register and attendance and proposes updates; the exam officer reviews and validates changes—especially grades—and publishes approved updates to the official records; the student has read-only access to published outputs (e.g., an exports/ area) and never writes to the source data. Access follows least-privilege practice with a group-owned directory and inherited group permissions to keep collaboration controlled and auditable.

## Statement of Problem
Student records are scattered across devices and open shared folders without proper access control. Anyone can change files without trace, versions conflict, and private data can leak. When files go missing or get corrupted, there’s no reliable backup, causing disputes and delays.

## Research Objectives
- To work in the terminal: create folders/files and navigate the filesystem using basic commands.
- To manage identities: create users and groups for teacher, exam_officer, and students.
- To control access: set ownership and permissions on records/ so staff can edit and students are read-only.
- To verify settings: quickly check who owns what and what each role can do.

## Project Steps
i.	Download Git Bash

ii.	Launch an EC2 Linux server & SSH into it

iii.	Open terminal & create project root folder with records/ + three files

iv.	Create Linux users & group (real Linux/WSL)

v.	Set ownership & permissions on records

## Project Implementation

### Step One: Download Git Bash

Git Bash is a Windows program that installs Git and a Bash (Unix-style) terminal, giving you a command line with many Linux-like tools so you can run Git and basic shell commands on Windows (it emulates Bash but isn’t full Linux).

- Go to the official download website for git bash. Paste the below in your browser
```bash
https://git-scm.com/downloads
```

- Select Download for Windows
  

 

- Select Git for Windows/x64 Setup
  

 

The exe file would download to your computer. Double-click the downloaded git bash exe to install.

- Your Git Bash terminal is ready
  

 
### Step 2: Sign to AWS and Create the EC2 instance (AWS Console)


- Visit the AWS Website
    - Go to the official AWS homepage: https://aws.amazon.com
    - Click “Create an AWS Account” at the top right corner of the page.
      

 
- Select New to AWS? Sign up
 


- Enter Account Details
    - Provide a valid email address that will be tied to your AWS root account.
    - Create a strong password for security.
    - Enter an AWS account name (this will identify your account).
- Verify Email Address
    - AWS sends a verification code or link to the email you provided.
    - Open your email inbox and verify the account to continue registration.
- Choose Account Type
    - Select Personal (for individual use) or Professional (for business/organization).
    - Fill in your name, phone number, and country/region.
    - Provide a valid billing address for verification.
- Add Payment Method
    - Enter a credit/debit card or an internationally accepted virtual card (e.g., Visa, Mastercard).
    - AWS will charge a small temporary fee (usually $1) for card verification, which is refunded.
    - Confirm that your card is active and authorized for online transactions.
- Verify Identity
  - Choose a phone verification method (SMS or voice call).
  - Enter the code sent to your phone to confirm your identity.
  - Select a Support Plan
  - Basic (Free) – Suitable for beginners.
- Sign In to the AWS Management Console
  - After successful verification, go to
    ```
    https://console.aws.amazon.com.
    ```
  - Log in with your root email and password.
  - You now have full access to AWS services.

- Sign in to AWS and Launch it
 


- Go to EC2 → Instances → Launch instances.
 


- Name: student-records-lab
 

- AMI (OS): Ubuntu Server 24.04 LTS (recommended for our commands).
 


- Instance type: t3.micro (Free Tier eligible).
 


- Key pair: Create new key pair → Type: RSA → Format: .pem → Download it (keep safe).
 


- Click Launch instance 
 


Next, we would need to SSH into our AWS Instance from our git bash

- Open your git-bash and run this command
```bash
cd Downloads
 ```



- Then run this with the Public IP of your instance to ssh into it
```bash
ssh -i "C:\Users\<YOU>\Downloads\mykey.pem" ec2-user@<PUBLIC_IP>
```




### Step 3: Open terminal & create project root folder with records/ + three files

- Create the project root folder named student-records. Run the below command
```bash
mkdir student-records
```



- Run this command to move into the just created student-records folder.
```bash
cd student-records
```

 
- Create a folder called records inside the student-records folder. Run;
```bash
mkdir records
```
 

- Run this command to move into the just created records folder.
```bash
cd records
```



- Create the student list file. Makes an empty file named student_list.txt. Run;
```bash
touch student_list.txt
```
- Create the grade file. Makes an empty file named grades.txt. Run;
```bash
touch grades.txt
```
- Create the attendance file. Makes an empty file named attendance.txt. Run;
```bash
touch attendance.txt
``` 


- To verify that all these files were created, run the command;
```bash
ls
```
 


- Add a header to the student list (column names). Run;
```bash
echo "ID,Name,Class" > student_list.txt
```
- Add a header to the grades file. Run;
```bash
echo "ID,Subject,Score" > grades.txt
```
- Add a header to the attendance file. Run;
```bash
echo "ID,Date,Present" > attendance.txt
```




- Add student row 1 to row 3. Run these commands one after another.
```bash
echo "1,John Doe,SS2" >> student_list.txt
echo "2,Jane Obi,SS1" >> student_list.txt
echo "3,Sani Musa,SS3" >> student_list.txt
``` 


- Add grade row for student ID 1 to student ID 3. Run these commands one after another.
```bash
echo "1,Math,85" >> grades.txt
echo "2,English,92" >> grades.txt
echo "3,Biology,78" >> grades.txt
```

 

- Add attendance for student ID 1 to student ID 3. Run these commands one after another.
```bash
echo "1,2025-08-28,Yes" >> attendance.txt
echo "2,2025-08-28,Yes" >> attendance.txt
echo "3,2025-08-28,No" >> attendance.txt
``` 


- Preview the student list. Run;
```bash
head -5 student_list.txt
``` 





- head -5 grades.txt. Run;
```bash
head -5 grades.txt
```



- Preview the attendance file. Run;
```bash
head -5 attendance.txt
```



### Step 4: Create Linux users & group (real Linux/WSL)
In this step, we’ll create 
i.	Users: teacher, exam_officer, student

ii.	Groups:
      - records_staff → for teacher + exam_officer (write/review rights to official records/)
      - students → for student accounts (read-only access to exports/ later)
      

- Create the two groups, the records_staff and students group. Run these commands one after another
```bash
sudo groupadd records_staff
sudo groupadd students
``` 




- Creates three user accounts, teacher, exam_officer, student. Run these commands;
```bash
sudo adduser --disabled-password --gecos "" teacher
```



```bash
sudo adduser --disabled-password --gecos "" exam_officer
```



```bash
sudo adduser --disabled-password --gecos "" student
```



- Now, let us add users to the right groups. Run these commands one after the other
```bash
sudo adduser teacher records_staff
sudo adduser exam_officer records_staff
sudo adduser student students
```



- Let us confirm our users and groups are created correctly. Run;
```bash
while IFS=: read -r user _; do printf "%s: " "$user"; id -nG "$user"; done < /etc/passwd
``` 



### Step 5: Set ownership & permissions on records
In this step, we make staff (records_staff) able to read & edit records/, and students (students) read-only.

- Allow staff (records_staff) to read & edit; set exam_officer as owner. Run the below command; the command recursively changes the owner of the records folder and everything inside it to the user exam_officer and the group records_staff.
```bash
sudo chown -R exam_officer:records_staff .
```



- Now, make records/ a private workspace where only the owner and staff group can fully work, and group ownership sticks for future content. Run;
```bash
sudo chmod 2770 .
```

 

- This command makes sure the staff group can read, edit, and navigate everything inside records/, without accidentally making normal text files executable.
```bash
sudo chmod -R g+rwX .
```



- Update your linux terminal. Run;
```bash
sudo apt-get update
sudo apt-get install -y acl
```



- Allow students (students) to read-only. The below command makes all student accounts read-only visitors to the records/ directory and its contents.
```bash
sudo setfacl -R -m g:students:rx records
sudo setfacl -d -m g:students:rx records
```
 


- Verify
```bash
ls -ld records
getfacl -p records | sed -n '1,20p'
```



The above verification shows,

- Staff (exam_officer + records_staff) can read and write.
- Students can read-only (no writing).
- Others are completely locked out.
- The setgid + default ACLs guarantee that these permissions apply consistently to any new files created inside.

## Conclusion
The Student Record Management System was successfully implemented using Linux users, groups, permissions, and ACLs to model a real school workflow. Teachers and the exam officer collaborate securely under the records_staff group, with the exam officer as owner to validate and publish updates. Students are restricted to read-only access, ensuring they can view but never alter official data. By combining group ownership, the setgid bit, and default ACLs, the system enforces least-privilege access, prevents unauthorized changes, and guarantees that future files inherit the correct rules. This provides a simple yet effective way to protect academic records, maintain integrity, and support reliable collaboration.

