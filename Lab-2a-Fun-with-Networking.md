In this lab you will continue to refine your skills and create a private networking environment via code. In addition we will introduce variables to make deploying with code much faster.

# Learning Objectives
- Introduction to Cloud Networks
- Introduction to Network Security Groups (NSG)
- Introduction to vNet Peering

# Required before getting started
- [ ] Access the Azure Portal https://portal.azure.com<br>(**Directory/Subscription : EY Sov Blue - DET002/AzureCSP_sovblue002_sub002**)
- [ ] Access your DevTest Labs VM via Bastion as described [here](https://github.com/ey-cloudengineering/cloud-bootcamp-2022-sept/wiki/Creating-Lab-Environment)
- [ ] Completion of Lab 1B.

# Lab Overview
The Primary goal for this lab is to get you familiar with basic Azure networking. This lab focuses primarily on vNet Peering and Network Security Groups (NSGs).
# Lab Setup

Connect to your Azure Dev Test Labs Bastion VM, clone/update the Git repository and then log into Azure CLI.  If you have already cloned the Git repo from Lab 1 then go to **Git Clone** otherwise clone the repository as described in **Git Pull**.

## Git Clone
Run this step if you did not already clone the repository in Lab 1.

1. Open a CLI (Command Line Interface) on your local computer (not on the virtual machine from the previous lab). For Windows this is a PowerShell terminal. For Mac this is Terminal.

Windows - Right Click Window Start Menu icon and select *Windows Powershell*

Mac - Press Command - Space and search for Terminal

2. Navigate to your documents folder or any other area in your workstation file system where you keep all your working files. For example I have created a folder called "source" in My Documents folder.
```
cd C:\Users\<username>\Documents\
mkdir source
cd source
```
3. Once there pull down the repository using the git clone command: 

```
git clone <git URL from breakout room handout>
```

This will create a folder called "cloud-bootcamp-xxx-xxx" containing all the code needed to run the labs.

## Git Pull
Run this step if you already cloned the repository in Lab 1.

Go to your source directory
```
cd C:\Users\<username>\Documents\source\cloud-bootcamp-xxx-xxx
```

Then run the command
```
git pull
```

## Azure Login

1. Next ensure you authenticate your PowerShell terminal to the Azure cloud service using the following command

```
az login --tenant <tenant ID from breakout room handout>
```



# Lab instructions
In this lab we will modify the variables file to launch the network environment in Azure.

## Create your own Resource Group
Follow the instructions from [Lab 1](../wiki/Lab-1a-Launching-your-First-Azure-VM) to create a new Resource Group with the naming convention _**rg-c101-lab02-syd-[2 letter initials][2 digits]**_ (e.g. rg-c101-lab02-syd-tn99)

## Editing your Infrastructure as code variables file

1. Open the file called "**variables.tf**" located in "lab_2 > lab_2a" in Visual Studio Code app

![image](https://user-images.githubusercontent.com/102702447/192198713-fc070e99-8085-4444-a6f1-3aedbee56032.png)

2. Within this file you will see resources with place holder values marked between a less than or greater than symbol "**<** **>**"
3. Modify the values based on the descriptor. Ensure to remove the less than or greater than symbols
4. <span style="color:red;">IMPORTANT Note: For the **"Subnet_allocated"** variable use the subnet allocated to you in the table linked here --> [Subnet Allocation Table](../wiki/Lab-2a-Subnet-Allocation-Table)</span> 

For example:
```
variable "resource_group_name" {
  description = "The name of your individual resource group name"
  default = "< your variable >"
}
```
in this example fill in the resource group name you created in the first step. For example "**rg-c101-lab02-syd-tn99**"
```
variable "resource_group_name" {
  description = "The name of your individual resource group name"
  default = "rg-c101-lab01-syd-tn99"
}
```
5. Continue through the entire file replacing these values. Use the Azure portal to find these values. in some cases you will need to use the .json file output since the web portal will not show all the resource details.

## Deploying your Infrastructure
Once you have updated the "**variables.tf**" Terraform file it's now time to deploy what you have described in code into your Azure environment.

1. Open your PowerShell app (or Terminal on Mac)
2. In your PowerShell app ensure you are in the same director as the "**web_app.tf**" file and all your changes from the previous steps have been saved
3. If not already done done use the following command below to authenticate to your Azure service:
```
az login
```
![image](https://user-images.githubusercontent.com/102702447/192197746-08db38bb-9b8d-43df-9ab6-503e0a960722.png)

4. Next we need to initialise the folder. This will read the first part of the "**web_app.tf**" file and look for the Provider section and download all the requirements to interact with Azure. Type the following in your PowerShell session:

```
terraform init
```

This will instruct the terraform application to parse the "**web_app.tf**" file and determine the cloud platform provider API to use.



5. Next we use the Terraform Plan to see what changes will be executed to our cloud platform before we apply any changes.

```
terraform plan
```
![image](https://user-images.githubusercontent.com/102702447/192198884-b5d964ce-85a6-4b6e-885b-9a474385222f.png)

6. If you see the above output with no errors you are ready to deploy. Use the terraform apply command to apply your changes to the cloud. If prompted, answer "yes".

```
terraform apply
```

this will take a few minutes to deploy. Once completed you should now see a new VM in your Resource group.

![image](https://user-images.githubusercontent.com/102702447/192198940-85c61d80-23cc-4c1c-9fb2-7f4453f16eb1.png)
![image](https://user-images.githubusercontent.com/102702447/192199088-ddb772bf-2e6a-4afe-ab61-c65548ef006d.png)

## Establish a peering Link between your virtual network and your lab VM
The next step in the lab is to establish a peering link so that you can access the deployed web application from your lab VM. This Peering link will essentially plug a virtual cable from the DevTest Labs network to your lab network.  

1. In the Azure Portal navigate to your resource group and click on the Network Resource

![image](https://user-images.githubusercontent.com/102702447/192199323-9fd5496c-4a5c-4c5d-878c-49b4701dce1e.png)

2. Click on "***Peerings***"

![image](https://user-images.githubusercontent.com/102702447/192199426-f1c489b3-3266-4b87-bf75-aad1b90cab45.png)

3. Then **"+ Add"**

![image](https://user-images.githubusercontent.com/102702447/192199482-1eec8213-ddd8-4b5b-9edc-6d02ec90ef81.png)

4. In the next page fill in the following

**This Virtual Network**
```
Peering link name: "<your initials with number suffix>-to-DevTestLabs"
```

**Remote Virtual Network**
```
Peering link name: "DevTestLabs-to-<your initials with number suffix>"
```

**Virtual Network:** 

```
vnet-cloud101-core-syd-dtlabs
```

5. Then Click **"Add"**

Should look similar to this.
![image](https://user-images.githubusercontent.com/102702447/192199602-da41eed6-d926-4398-9b09-607f35fa48bd.png)


Once deployed the peering should look like this:

![image](https://user-images.githubusercontent.com/102702447/192199660-9c9b98c0-d3db-4fd3-a142-32196904c57c.png)


Great! Peering Completed.

## Find your web application URL
1. Navigate back to your resource group and select the container instance

![image](https://user-images.githubusercontent.com/102702447/192199751-c5b2f258-d0da-4144-a985-3605a881741a.png)

2. Take note of the IP of your application IP under **"IP Address (Private)"**

![image](https://user-images.githubusercontent.com/102702447/192199813-12c60da9-933d-444a-a235-1a20035dd678.png)

## Try to connect to the web application endpoint

1. From you DevTest Labs VM (via Bastion) open Edge

2. Navigate to the IP your noted down your Application Private IP

for example:
```
http://10.10.100.4
```

You should get an error loading this page.
![image](https://user-images.githubusercontent.com/102702447/192199848-bf282243-187a-4da4-ac4c-5a88bff187ff.png)


This is ok we haven't setup the Security Groups yet.
Let's do that now.

## Configuring Security Groups to allow Application Access
1. In the portal click on the "Network Security Group" resource

![image](https://user-images.githubusercontent.com/102702447/192199908-a0e0734e-49f3-4506-8fdf-8435cedeef36.png)


2. You will be presented with a page with a bunch or rules. Locate the Inbound rule labelled "HTTP-Service" and click it

![image](https://user-images.githubusercontent.com/102702447/192199998-49cbebb1-9f6e-4141-ba4e-6209c6e48200.png)

3. You will be presented with a side bar with parameters you can change to the settings below and then click Save.

```
Source: IP Addresses
Source IP Address: 10.0.0.0/20
Service: HTTP
Action: Allow
Priority: 100
```

![image](https://user-images.githubusercontent.com/102702447/192200244-c52bf31c-f73f-4360-a4e4-bc40c41831c0.png)


This just updated the security group to allow http (port 80) traffic to your web application!

4. The changes will take 2-5min to take effect. Switch back to your DevTest Labs VM and keep refreshing the Edge Window.

5. Once the changes apply you will see your application!! Give it a go! 

You have 3 attempts. Once done post your highest score on the Chat :D

![image](https://user-images.githubusercontent.com/102702447/192200346-66a43c35-d837-4d4b-810a-011a2170d9c6.png)

Congratulations This Concludes Lab 2a!

[Home](../wiki)
