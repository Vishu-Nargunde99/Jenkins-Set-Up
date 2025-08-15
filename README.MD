# Set-Up Jenkins Server On Ec2

## Introduction
This guide provides step-by-step instructions for setting up a Jenkins server to automate builds, testing, and deployment workflows. Jenkins is an open-source automation server that enables developers and DevOps teams to implement Continuous Integration (CI) and Continuous Deployment (CD) pipelines.
Whether you are a beginner exploring CI/CD or an experienced engineer setting up a production pipeline, this guide helps you get Jenkins running quickly and efficiently.

### What is Jenkins?
Jenkins is an open-source automation server that helps developers and DevOps teams automate the process of building, testing, and deploying software. It is widely used for implementing Continuous Integration (CI) and Continuous Deployment (CD), ensuring that code changes are quickly integrated, tested, and delivered to production. Jenkins works by connecting to version control systems like Git, GitHub, GitLab, or Bitbucket, detecting code changes through webhooks or scheduled jobs, and then executing predefined steps such as compiling code, running tests, and deploying applications


## Step 1 : Lunch Instance 

Create one instnace with below parameter
- Name - Jenkins-Server
- Application and OS Images - Ubuntu
- Instance type - t2.micro 
- Key pair - "Your-key-pair"
- security groups - "existing Sg "
- Lunch Instnace

![project screenshot](/Images/jenkins.PNG)

Configure in security inbound rule 
- ssh - 22 - anywhere
- HTTP - 80 - anywhere
- HTTPS - 443 - anywhere
- Custome TCP - 8080 - 

![project screenshot](/Images/Sg.PNG)

take ssh of jenkin-server on gitbash 
```
ssh -i "Jenkins-Key-Pair.pem" ubuntu@ec2-3-85-207-118.compute-1.amazonaws.com
```

## Step 2 : Install the jenkins 
First we have to install the jenkins on our machine 
- First update is OS 
```
sudo apt update 
```
- Then Install Java 
bcz jenkins tool is writing in java language . java is dependancy of jenkins.
```
sudo apt install openjdk-17-jdk -y
```
- Then you have to run below cmd for install jenkins 
```
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```
- Now check the jenkins and java installed or not
```
jenkins --version 
java --version
```
- Check the jenkins status
```
sudo systemctl status jenkins
```
- Enable the jenkins 
```
sudo systemctl enable jenkins
```
- Now Check the jenkins is running on webrowser
```
    <public-ip>:8080
```

## Step 3 : Configure The Jenkins

When you check the jenkins is running on webrowser 

![project screenshot](/Images/jenkins%201.PNG)

Here you can see the there is directory path 
```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
copy above cmd and run on bash terminal then copy the key and paste in open window in browser

![project screenshot](/Images/jenkins%202.PNG)

click on continue 

Now open the new terminal 
![project screenshot](/Images/jenkins%203.PNG)

select the "select plugins to install"
![projcet screenshot](/Images/jenkins%204.PNG)

Now click on None because we have to install plugins whenever we need any plugins. 
And click on install 

![project screenshot](/Images/jenkins%205.PNG)
Give the parameters 
- Username - Admin
- Password - Admin
- Confirm Password - Admin
- Full Name -  "Your Name"
- click on Save and Continue
- Next Click "Save and continue"
- Click on "Start using jenkins"

![project screenshot](/Images/jenkins%206.PNG)

## Step 4 : Configure Jenkins User
Now we have add jenkins user to sudoser file to give all super user permission.
First we have to give user permission on sudoers file for that you have to use below cmd 
```
sudo chmod 744 /etc/sudoers
```
use below cmd to open sudoers
```
sudo vim /etc/sudoers
```
Insert The below line in under user privilege specifications 
```
jenkins ALL:(ALL:ALL) NOPASSWD:ALL
```
then Save the file 
```
esc+:wq
```
Congraulation! your jenkins set-up is done.

