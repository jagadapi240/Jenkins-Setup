# Jenkins Setup on AWS EC2 & First Freestyle Job

This documentation contains the full installation of Jenkins on AWS EC2 Ubuntu Server along with the creation and execution of first Jenkins freestyle job.

---

## Project Summary

| Item | Details |
|------|---------|
| Cloud | AWS EC2 |
| OS | Ubuntu Linux |
| Jenkins | Debian LTS |
| Java | OpenJDK 21 |
| Job | Freestyle |
| Output | jenkins.txt in Jenkins workspace |

---

## Steps to Install & Configure Jenkins

### Connect to EC2

ssh -i "Linux-Practice.pem" ubuntu@ec2-51-21-169-255.eu-north-1.compute.amazonaws.com

<img width="1920" height="1080" alt="13" src="https://github.com/user-attachments/assets/092a42c4-6144-4986-a789-721a35526acc" />

### Update Server & Set Hostname (Optional)

sudo hostnamectl set-hostname jenkins
sudo init 6

### Install Java

sudo apt update
sudo apt install openjdk-21-jre-headless -y
java --version

### Install Jenkins

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
sudo systemctl enable jenkins
sudo systemctl start jenkins

<img width="1898" height="392" alt="14" src="https://github.com/user-attachments/assets/1a7c0c9b-6e83-49f1-aa7e-2518fad0ed6a" />


### Access Jenkins

Open in browser:

http://51.21.169.255:8080

Retrieve admin password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Login → Install Suggested Plugins → Create Admin User → Jenkins Dashboard Loaded ✅

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/0cb9bd42-7387-40a8-a110-6f75ee84c598" />
<img width="1083" height="88" alt="2" src="https://github.com/user-attachments/assets/6bc8ebce-144b-4f2f-8f57-1b958a053b0a" />
<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/c773770a-0a07-41fb-9453-f6e9d4f7da24" />


---

## Create First Freestyle Job (1st-job)

Dashboard → New Item → Freestyle Project → Name: 1st-job

Add Build Step → Execute Shell:

echo "Welcome to Jenkins lab" > jenkins.txt

Save → Build Now ✅

### Verify output inside server

cd /var/lib/jenkins/workspace/1st-job/
ls
cat jenkins.txt

Expected:

Welcome to Jenkins lab

<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/f7b2c60a-7d7f-4c8f-ba00-71110694609c" />
<img width="1920" height="1080" alt="7" src="https://github.com/user-attachments/assets/37a0636a-eff2-41a0-b320-063ecd6d5e29" />
<img width="1920" height="1080" alt="8" src="https://github.com/user-attachments/assets/dbddbe98-d302-4089-92c4-5bacd598bf3e" />
<img width="1920" height="1080" alt="9" src="https://github.com/user-attachments/assets/1303fbbc-5ab7-49d1-b140-4ab4ff68d0a0" />
<img width="1920" height="1080" alt="10" src="https://github.com/user-attachments/assets/28cb9400-c2a0-4d9c-a54d-c3a09ac5155d" />
<img width="1920" height="1080" alt="11" src="https://github.com/user-attachments/assets/5e64d177-77b7-4d75-aa9a-0e9df5195339" />

---

## Workspace Path

/var/lib/jenkins/workspace/1st-job/jenkins.txt

<img width="1732" height="408" alt="12" src="https://github.com/user-attachments/assets/ab236f15-2d28-47ea-9230-bda63415c592" />

---


## Conclusion

✅ Jenkins installed successfully  
✅ Login & plugin configuration completed  
✅ First CI job executed successfully  
✅ Output file generated in workspace  

---

## Author

Sivaiah Jagadapi  
DevOps Engineer
