[[_TOC_]]

# Required before getting started
- [ ] Lab Environment VM. The environment was created as part of day 1 Lab. https://github.com/ey-cloudengineering/cloud-bootcamp-2022-sept/wiki/Creating-Lab-Environment 
- Account on [Github](https://github.com)
- Supply your account name to the instructor to add to the lab repo

# Lab instructions

The lab will simulate being part of a development team working on an application. Our team has followed DevOps practices and setup the relevant CI/CD pipelines. Each of us will create a branch for our contribution to the project, work on the branch before creating a pull request with our changes.
The lab uses the basic website Docker Container we used in lab 3a. The website was updated but is now missing a lot of content, we have all been tasked with creating that content.

The current production website URL will be provided by the instructor.

![image](https://user-images.githubusercontent.com/68767923/197770583-4321df27-b5bf-4f11-bc31-686252426702.png)

## Clone the GIT repository
First we need to setup your workstation for the lab project environment. This will require you to download content from the GitHub repository. Before proceeding please ensure you have successfully installed all required development tools located in [Installing Dev Tools
](/Azure-Basics-Introductions/Installing-Dev-Tools) guide.

1. Open the GitHub Repo
2. Click on the Green Code button. Select HTTPS and click the double square icon to copy the link.
![image](https://user-images.githubusercontent.com/68767923/197771389-ebe14fe9-d5bc-4522-a9a3-142a22f9c252.png)
3. Open a PowerShell terminal
4. Navigate to the source folder created in lab 1b.
```
cd Documents\source
```
5. Clone the lab 4 repo.
```
git clone <paste url from clone button>
```
6. Change folders to the ld-lab-lab04-students folder.
```
cd ld-lab-lab04-students
```
![image](https://user-images.githubusercontent.com/68767923/197772861-258eb053-b46b-4e47-904e-8dbed3b6ab15.png)


## Creating a GIT branch

When contributing to a repository of code, a branch is created where the changes are made and reviewed before pulling them back into the source. The source branch maybe the main/master branch or another branch. For this exercise we will be branching from main and making our changes in there.
> **Tip:** For this lab we are using git on the command line. There are many applications that can be used to interact with git including Visual Studio Code.
1. Setup Git
Git needs our email address and name to attach to git commits for records. We need to set these.
> **This information will be public so you may not want to put real details in for this exercise**

a. In the PowerShell window set your name
```
git config --global user.name "Your Name"
```
b. Set your email address
```
git config --global user.email "you@example.com"
```

2. Create a new branch with the name <initials>-web. (Make sure you use -)
> **Tip:** Most teams create a naming convention for branches to allow for quick identification of what the branch is for. When using Agile in DevOps, work is broken down into stories. Tools such as Jira assign a unique identifier to each story. It is a good idea to use this as part of the branch name.

a. List the branches we have on our local machine
```
git branch 
```
b. Ensure main has a * next to it indicating that is the branch in use.

c. Pull the latest copy of the main branch down. This pulls the latest commits from the git repository main branch to ensure our local copy is up to date.
```
git pull
```
![image](https://user-images.githubusercontent.com/68767923/197777537-2cce5d86-196a-4f1e-871a-e6b4c0a11ae1.png)

c. Create the branch
```
git branch <initials>-web
```
d. List the branches now available.
```
git branch
```
e. Switch to the new branch we have created.
```
git checkout <initials>-web
```
f. Check we have switched to the new branch. The branch <initials>-web should have a * next to it.
```
git branch
```
![image](https://user-images.githubusercontent.com/68767923/197774030-74a54cc3-4918-4e64-b77b-c925a90a1396.png)

g. Push the branch back to the repo
```
git push origin <initials>-web
```
If you receive this error, you are not a collaborator on the repository. Please ask for help in the training session.
![image](https://user-images.githubusercontent.com/68767923/197775274-15181681-10f6-4e01-b084-febc7d438f78.png)

Upon successful upload you should receive:
![image](https://user-images.githubusercontent.com/68767923/197775360-0450889e-16aa-4be9-8062-94dd94306d32.png)


> **Tip:** When creating a branch using this method we are creating it in our local repository. This means it is private and is not visible in the git repository in GitHub until we decide to publish it. We publish the branch by pushing it back to the repository so it's visible to all users of the repository. 

## Create your contribution to the project.
Now that the repository has been branched. We can safely work in that branch without our changes impacting the main branch. If we break anything during our development, no one will be any the wiser.

The task is to create webpages to fix the broken link. You were assigned a number corresponding to a XXX-web.html at the start of the lab.

1. Navigate to the html folder under the docker folder.
```
cd docker/html
```
2. Use your favorite editor to create xxx-web.html. I'm using 145 as an example.
```
code 145-web.html
```
![image](https://user-images.githubusercontent.com/68767923/197778292-2cf1c603-7899-48bc-8177-231c0898c4c6.png)

3. Populate the webpage with the following code. Be sure to include your number so you can identify your change. Anyone with HTML skills feel free to add more!
```
<html>
  <body style="background-color:#33475b">
    <h1>This is a contribution by 200</h1>
    <p>My first DevOps Project</p>
  </body>
</html>
```
4. Change the background colour to make the page unique. Code automatically brings up a colour picker in a square next to the existing colour. Select something unique!
![image](https://user-images.githubusercontent.com/68767923/197778979-f8742c41-e418-4087-9095-ce797014600d.png)

5. Save the file

## Stage and Commit the changes.
To update our branch we need to stage and commit the code changes. We can choose to stage any files added, deleted and modified. The commit will capture the state of the branch at that point in time. We are going to stage and commit our individual website changes.

1. Add the new file to the staging area
```
git add 145-web.html
```
2. Check the status of git. Ensure you new web page as listed as a new file.
```
git status
```
![image](https://user-images.githubusercontent.com/68767923/197779476-afe903ad-37aa-4416-8e8b-3cebf6af71fc.png)

3. Commit the change with a message that describes what the change does.
```
git commit -m "Added missing web pages 200-web.html"
```
![image](https://user-images.githubusercontent.com/68767923/197779668-7ff78fc3-2c28-42f5-a08d-4afce0bd3437.png)

## Push our commits to the GitHub repository
Up until now, the changes we have created only existed on our local machine. The GitHub repository has the branch from when we started but no commits. If we lost our local machine, the changes would have never occurred. It is best practice to commit often with small complete changes. Then push your branch back to the repository.

1. Push our commits back to the GibHub repository
```
git push origin <initials>_web
```
![image](https://user-images.githubusercontent.com/68767923/197779923-0614b5ae-10fc-4c40-adbd-a30efe8b5579.png)

## Review our changes and create a Pull Request
We need to check our commit contains the changes we were expecting and create a Pull Request to request our code be merged into the main branch.
1. Open the repo in the GitHub webpage.
2. Select Branches.

![image](https://user-images.githubusercontent.com/68767923/197780434-8bde0962-cc19-4d8e-bf0c-6f2ec8d159ea.png)

3. Click New pull request next to your branch.

![image](https://user-images.githubusercontent.com/68767923/197780700-9c674bdc-73c2-45f3-8c14-1675049db544.png)

4. Review the changed files at the bottom to ensure the correct changes will be made.

![image](https://user-images.githubusercontent.com/68767923/197780985-eb691bd9-20b0-47e2-b7bd-58c4b4bdf6c9.png)

5. Click on reviewers to the right and add your assigned reviewer.

6. Click on Assignees on the right and add your assigned reviewer.

![image](https://user-images.githubusercontent.com/68767923/197781173-ff66fae1-5d45-4a64-90ca-f6c91322cb86.png)

7. Add some comments and Click Create pull request when completed.

![image](https://user-images.githubusercontent.com/68767923/197781332-84450e8b-a52c-4433-a7a3-a3f7f4858883.png)

8. After a few seconds the automatic CI process will kick off the build

![image](https://user-images.githubusercontent.com/68767923/197781590-1c1e1b2b-f83c-47b3-9031-e3660643aa5a.png)

## Check the results of the CI pipeline
The code changes we made now go through a test pipeline as part of the Continuous Integration cycle. We need run a test over the code and have a reviewer review the code before merging the code to main.
1. Click the Details button next to the Pull_Request_CD / build-and-deploy line.

![image](https://user-images.githubusercontent.com/68767923/197781776-7c53fc7c-2184-451f-96cf-8759c171fd10.png)

2. Observe the job required to deploy your webpage into a Kubernetes Namespace. Same as Lab3!

![image](https://user-images.githubusercontent.com/68767923/197781987-3032258a-57f6-4457-a2a3-f44b743c2cc9.png)

3. Once Complete Job has a tick open a browser. Either on the DevTest Labs VM or your local browser.

4. Navigate to http://supplied IP/branch name/

For this example it is http://supplied IP/jw42-web/

This is the website based on your code live! Are the changes you made in one of the frames?

![image](https://user-images.githubusercontent.com/68767923/197783302-fea3d193-7d53-40cc-8a1f-db9fafddf3a0.png)


> **Explainer: What happened in this pipeline?**
Pipelines can be configured to do many things. They can run automated tests over the code to check the code and help prevent issues from being merged into main. They will also compile code if required.
In this case, the pipeline automatically built the docker container used in Lab 3a incorporating the extra HTML page and pushed it to the Azure Docker registry in our Azure subscription. The next stage of the pipeline deployed the new container to a new Kubernetes Namespace, just like Lab 3b. The end result is a temporary environment that can be used to validate the code changes.
