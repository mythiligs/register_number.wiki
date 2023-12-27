
Q1: Virtualization 
1.	Download and install Virtual Box 
  
![virtual box](https://github.com/mythiligs/register_number/assets/153058469/4a376fbe-bfd6-408a-982a-84c77e48a993)
2.	Download the Ubuntu VM from osboxes.org (https://www.osboxes.org/) 
a.	Image: Ubuntu 23.10 Mantic Minotaur
b.	Type: VirtualBox (VDI) 64bit

![ubuntu download](https://github.com/mythiligs/register_number/assets/153058469/788a737f-b901-4e41-9d48-c74aa4c82e9a)
3.	Import the Ubuntu VM in the virtual box by creating a new VM
![import ubuntu VM in virtual box](https://github.com/mythiligs/register_number/assets/153058469/053486b5-b987-44be-896c-31c351b6c677)
4.	Take the screenshot of the login screen of the Ubuntu OS. 
![1 login page](https://github.com/mythiligs/register_number/assets/153058469/e6846726-d1c6-4a41-bfb9-0aff66b673fc)

2.Git + GitHub 
1.	Install Git in the Ubuntu VM and take the screenshot of git version that you have installed. 
![2) 1 git in ubuntu](https://github.com/mythiligs/register_number/assets/153058469/f04c76b8-62e5-463c-9328-8d42ad2db82f)

2.	Create GitHub account with personal mail ID. 
![2 git account](https://github.com/mythiligs/register_number/assets/153058469/8c84d6ae-99ab-4b1c-b302-1c947148a549)
3.	Create a remote repo in Github account with the name as register_number. 
![2) 3 file creation](https://github.com/mythiligs/register_number/assets/153058469/fcdeef87-b793-4250-8dd7-e9a2aad83ac7)
4.	Create a file with in the format register_number.txt: 1M
a.	Name:
b.	Department:
c.	Year:
d.	Register Number:
e.	Area of Interest:
![2 4 file with our details](https://github.com/mythiligs/register_number/assets/153058469/54d27620-77f0-4936-8031-1502bca7a871)
5.	Add the file to the staging area.
![2 5 add](https://github.com/mythiligs/register_number/assets/153058469/445327a4-0b91-4998-b07c-08e684acf1fc)
6.	Commit the file to the repo. 
![2 6 commit](https://github.com/mythiligs/register_number/assets/153058469/1f9b2ef7-0cd0-4b27-ba45-64ce7cbe128a)
7.	Push the file to the remote repo.
![Screenshot 2023-12-28 014044](https://github.com/mythiligs/register_number/assets/153058469/d3b14990-65d1-4818-b387-538201d06093)

8.	Add the screenshot for each step in GitHub Wiki with the topics and commands

Q3: Jenkins 
1.	Download and install Jenkins in the Ubuntu 
![3 1](https://github.com/mythiligs/register_number/assets/153058469/cfad4176-ca82-498d-8905-fc1b6b67fc87)
2.	Configure Jenkins with the user name of your register number and take the screenshot of the homepage 
![3 2](https://github.com/mythiligs/register_number/assets/153058469/ebe1f12c-a5cb-4faa-ab77-4496f5d0ceb7)
3.	Create a freestyle project with the name of REGISTER_NUMBER_CI_JOB to display your register number using echo command 
![3 3](https://github.com/mythiligs/register_number/assets/153058469/8705eafc-70d8-4362-a60d-c0053c584f65)
4.	Add the screenshot for each step in GitHub Wiki with the topics and commands
![Screenshot 2023-12-27 153326](https://github.com/mythiligs/register_number/assets/153058469/2ad4f450-5838-4c8f-91a9-0d56f8cc337e)


Q4: Create react app 
1.	Create a basic react app 
![Screenshot 2023-12-07 121656](https://github.com/mythiligs/register_number/assets/153058469/5e8fe6d1-abd6-4df5-aa54-9fb73c608400)

2.	Edit the app to display the below mentioned details: 2M
a.	Name:
b.	Department:
c.	Year:
d.	Register Number:
e.	Area of Interest:
![image](https://github.com/mythiligs/register_number/assets/153058469/c8c5929b-6399-4d48-8a62-7bae71f98cf6)

3.Test the app locally and take the screenshot 
![Screenshot 2023-12-27 212532](https://github.com/mythiligs/register_number/assets/153058469/0d106a76-7967-4672-ba6f-e7502ecf7335)

![Screenshot 2023-12-27 212509](https://github.com/mythiligs/register_number/assets/153058469/1d8b9d65-2966-4c26-aaa1-0efa6c554e02)
4.Deploy the same app in Github Pages 
5.Add the screenshot for each step in GitHub Wiki with the topics and commands 

Q5: Deploy the app in Github Pages via Jenkins 
1.	Create a new freestyle job in Jenkins with the name of REGISTER_NUMBER_REACT_JOB
2.	Automate the deployment of above created code in this job. The job should be successfully executed  
3.	Add the screenshot for each step in GitHub Wiki with the topics and commands 3M

Q6: Video Creation Assignment: DevOps in 3 Minutes: 
https://drive.google.com/file/d/1JEJ17hqjr8B3v00gXiMqJdBX_PfGeaF-/view?usp=drivesdk


                    ASSIGNMENT 2
Q1: Configuration Management | Ansible 8M
1.	Download and install Ansible in the Ubuntu VM 1M

2.	Write a playbook to perform the below mentioned things: 5M
a.	Create a file named Registration_Number.txt 
b.	Create a file named Registration_Number
c.	Install the package called tree

3.	Commit the Ansible playbook to GitHub repo 1M

4.	Document all the steps with screenshots in GitHub Wiki 1M

: Containerization and Orchestration | Docker 7M
1.	Download and install Docker in the Ubuntu VM 1M
![Screenshot 2023-12-27 073141](https://github.com/mythiligs/register_number/assets/153058469/6de59ef7-6c71-4a39-b468-0dee1af87eb0)

2.	Create an account in DockerHub with the personal email ID 1M
![Screenshot 2023-12-27 075253](https://github.com/mythiligs/register_number/assets/153058469/d1fdcdb4-bdf1-474c-ad89-faca96f38a99)

3.	Do the following things in the Docker: 4M
a.	Pull the image called alpine
b.	Tag the alpine image with your register_number
c.	Push the new image to the dockerhub

4.	Document all the steps with screenshots in GitHub Wiki 1M

Q3: Prometheus 5M
1.	Download and install Prometheus in the Ubuntu VM 1M
![promethus install](https://github.com/mythiligs/register_number/assets/153058469/2947d34d-7d1c-4b95-a4f3-f375996797e2)

2.	Configure Prometheus to scrape basic metrics from the machine itself. 1M
![promethus configure](https://github.com/mythiligs/register_number/assets/153058469/34da02e4-2689-4a36-8dd0-d0ae56977758)

3.	Confirm that Prometheus is up and running by accessing its web interface 1M
![promethus install - Copy](https://github.com/mythiligs/register_number/assets/153058469/82c7b592-3415-472b-9574-4790b19e6617)

4.	Check the "Targets" page to ensure that Prometheus is successfully scraping metrics. 1M
![promethus target](https://github.com/mythiligs/register_number/assets/153058469/635fd0f7-36aa-4ba1-a0c9-99a0543f222f)

5.	Document all the steps in GitHub Wiki 1M

Q4: Grafana 5M
1.	Download and install Grafana in the Ubuntu VM 1M
![Screenshot 2023-12-27 131724](https://github.com/mythiligs/register_number/assets/153058469/7b106a7a-fd14-42eb-800e-6a0fea7793c9)
2.	Configure Prometheus as a data source in Grafana. 1M
![Screenshot 2023-12-27 131526](https://github.com/mythiligs/register_number/assets/153058469/962cced8-54cb-4f26-b99f-0ed72fb06094)
![image](https://github.com/mythiligs/register_number/assets/153058469/da3e13ea-6483-4135-8bbf-29a81fd85923)

3.	Create a simple Grafana dashboard that visualizes metrics collected by Prometheus 2M
![image](https://github.com/mythiligs/register_number/assets/153058469/abf561e2-b2a3-4595-895f-307bb7a90cd4)

4.	Document all the steps in GitHub Wiki 1M

Q5: Poster Designing and Presentation: 9M
1.	Create a poster by taking any one of the topics in the given syllabus of DevOps. 
2.	Please feel free to use any tool by your own. 
3.	This should be printed in an A3 Sheet.
4.	This is a not a group project.
Deliverables: 
•	Poster soft copy
•	Poster hard copy (A3 Sheet)
https://drive.google.com/file/d/1JSNPfnnDaGDby0rwQPDbBANA15t9C0rV/view?usp=drivesdk

Q6: Case Studies of Successful DevOps Implementations: 
https://docs.google.com/presentation/d/1J_5n6cR15zMpJd80Re6ZnSfFXzLR2EEF/edit?usp=drivesdk&ouid=107788391047601091465&rtpof=true&sd=true


Q7: LinkedIn Post: 
https://www.linkedin.com/posts/mythili-gopinathan-1a9b63244_i-am-happy-to-share-that-i-have-learned-about-activity-7145840438686400512-hIEi?utm_source=share&utm_medium=member_desktop

Q8: Dev.to Post
![Screenshot 2023-12-27 224941](https://github.com/mythiligs/register_number/assets/153058469/d04d8dd8-986f-4b44-9ec4-fdbbd9d10c7f)
a. Programming Language used to create that tool:Ruby
b. Parent Company of that tool: Mitchell Hashimoto and Armon Dadgar.
c. Tool Overview: Purpose and Functionality:Environment Provisioning,Cross-Platform Compatibility,Reproducibility.
d. Logo of that tool
![image](https://github.com/mythiligs/register_number/assets/153058469/30d0d553-513f-4c3b-8e7b-af7c5a709376)
e.	Whether it is open source or paid one:Vagrant is an open-source tool developed by HashiCorp






























































