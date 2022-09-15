In this lab you will continue to refine your skills and launch multiple VMs via code. In addition we will introduce variables to make deploying with code much faster.

[[_TOC_]]

# Learning Objectives
- Introduction to the count attribute
- Using Variables file with Terraform

# Required before getting started
- [ ] Completion of Lab 1B.

# Lab Overview
The primary goal for this lab to rapidly deploy multiple VM's using variables to eliminate repeat value declaration in your main Terraform file.

# Lab Setup

First we need to setup your workstation for the lab environment. This will require you to install tools and download content from the Azure DevOps GIT repository. The required tools have been installed on your Azure Dev Test Labs VM.

1. Open a PowerShell terminal
1. Navigate to where you pulled down the terraform files from the previous exercise and open the lab_1c folder.
```
cd Users\<username>\Documents\source\cloud-bootcamp-2022-sept\lab_1\lab_1c\
```

3. next ensure you authenticate your powershell terminal to the Azure cloud service using the following command

```
az login --tenant <Tenant ID from breakout room handout>
```
![image](https://user-images.githubusercontent.com/68767923/190290791-bce0a9be-7532-473e-8cdc-596ad5f90329.png)

# Lab instructions
In this lab we will modify the variables file to launch 3 VM's in Azure.


## Editing your Infrastructure as code file

1. Open the file called "**variables.tf**" located in "lab_1 > lab_1c" in Visual Studio Code app

![image](https://user-images.githubusercontent.com/68767923/190290819-bf551e66-f996-4133-aac4-a870ed4aa254.png)

2. Within this file you will see resources with place holder values marked between a less than or greater than symbol "**<** **>**"
3. Modify the values based on the descriptor. Ensure to remove the less than or greater than symbols

For example:
```
variable "resource_group_name" {
  description = "The name of your individual resource group name"
  default = "< your variable >"
}
```
in this example fill in the resource group name you used in the first lab. In my case it will be "**rg_tt01**"
```
variable "resource_group_name" {
  description = "The name of your individual resource group name"
  default = "rg_tt01"
}
```
4. Continue through the entire file replacing these values. Use the Azure portal to find these values. in some cases you will need to use the .json file output since the web portal will not show all the resource details.

## Deploying your Infrastructure
Once you have updated the "**variables.tf**" Terraform file it's now time to deploy what you have described in code into your Azure environment.

1. Open your PowerShell app
2. In your PowerShell app ensure you are in the same directory as the "**multiple_vm.tf**" file and all your changes from the previous steps have been saved
3. Use the following command below in PowerShell to authenticate to your Azure service
```
az login
```
![image](https://user-images.githubusercontent.com/68767923/190291021-9c113b58-6b72-4fc5-8fb7-57309dda33fe.png)



4. Next we need to initialise the folder. This will read the first part of the "**multiple_vm.tf**" file and look for the Provider section and download all the requirements to interact with Azure. Type the following in your powershell session

```
terraform init
```

This will instruct the terraform application to parse the "**multiple_vm.tf**" file and determine the cloud platform provider API to use.

![image](https://user-images.githubusercontent.com/68767923/190291108-655f180c-eb41-4aa5-a2f8-fcc3adcf0661.png)

5. Next we use the Terraform Plan to see what changes will be executed to our cloud platform before we apply any changes

```
terraform plan
```
![image](https://user-images.githubusercontent.com/68767923/190291204-81bdfebb-7bbe-4209-8e54-58f5cf74f337.png)

6. If you see the above output with no errors you are ready to deploy. Use the terraform apply command to apply your changes to the cloud. Answer yes when prompted

```
terraform apply
```

![image](https://user-images.githubusercontent.com/68767923/190291245-40071abb-0180-4a72-b620-66336986c651.png)

this will take a few minuets to deploy. Once completed you should now see a new VM in your Resource group.

![image](https://user-images.githubusercontent.com/68767923/190291321-04885468-4ac6-4da7-b322-2b62a2eadd7e.png)

![image](https://user-images.githubusercontent.com/68767923/190291470-64ad8d3a-64a7-4137-9f73-611784064a79.png)

## Change the number of VM's Deployed
Now that you have successfully deployed multiple machine. Let's scale up and increase the number of VM's from 2 to 4.

1. Open the file called "**variables.tf**" located in "lab_1 > lab_1c" in your editor

![image](https://user-images.githubusercontent.com/68767923/190291495-dcaf4f4b-8f27-4f1a-99d6-9f4674870b71.png)

2. Edit the variable called "**number_of_vm**" and change the default vaule from 2 to 4

```
variable "number_of_vm" {
  description = "Enter the number of VM's to create"
  default = 2
}
```
to
```
variable "number_of_vm" {
  description = "Enter the number of VM's to create"
  default = 4
}
```
![image](https://user-images.githubusercontent.com/68767923/190291523-05f9f414-3958-4c72-a3fc-300258842913.png)

3. Save the file
4. Navigate back to your PowerShell app
5. Start the re-deploy by checking for all the changes using "**Terraform Plan**" to see what changes will be executed to our clout platform before we apply any changes

```
terraform plan
```
![image](https://user-images.githubusercontent.com/68767923/190291646-06c08577-2fb9-4c27-9c8a-aef024b10f94.png)

6. If you see the above output with no errors you are ready to deploy. Use the terraform apply command to apply your changes to the cloud. Answer yes when prompted

```
terraform apply
```

![image](https://user-images.githubusercontent.com/68767923/190291702-f3575c7e-4110-4cd8-8f02-4ed3710d2d3d.png)

this will take a few minuets to deploy. Once completed there should now be 4 VM's instead of 2!

![image](https://user-images.githubusercontent.com/68767923/190291760-4ea97a9d-f0db-4c04-92a2-49eaa0cbbaf4.png)

from

![image](https://user-images.githubusercontent.com/68767923/190291917-8074ef5b-15ef-454d-a9b7-3a4d7e4c8c31.png)

to

![image](https://user-images.githubusercontent.com/68767923/190292035-4368ef3c-e795-4807-8c06-bba75e46485b.png)

# Clean Up

1. Navigate to the Azure Portal
2. Locate your resource group
3. Delete the resource group

Congratulations This Concludes Lab 1!

[Home](../wiki)
