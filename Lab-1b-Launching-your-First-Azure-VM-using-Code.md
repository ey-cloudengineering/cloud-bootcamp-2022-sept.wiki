In this exercise you will replicate the same actions in Lab 1a but in code. Keep in mind when working through this lab the same resources (Network, subnet, storage, port access) will be created. This lab will introduce you to the fundamentals of Infrastructure as Code (IaC).

[[_TOC_]]

# Learning Objectives
- Introduction to IaC
- Terraform Overview
- Configuration Language
- Resource blocks

# Required before getting started
- [ ] Access the Azure Portal
- [ ] Completion of Lab 1a
- [ ] [[Creating Lab Environment]]

# Lab Overview
In this lab you will be able to deploy a new VM using code and parameters found in the Azure portal.

# Lab Setup

Connect to your Azure Dev Test Labs Bastion VM from [[Creating Lab Environment]]

## Git Clone

1. Open a CLI (Command Line Interface) on the bastion Dev Test Labs VM (not on the virtual machine from the previous lab). For Windows this is a PowerShell terminal. For Mac this is Terminal.

Windows - Right Click Window Start Menu icon and select *Windows Powershell*

Mac - Press Command - Space and search for Terminal

2. Navigate to your documents folder or any other area in your workstation file system where you keep all your working files. For example I have created a folder called "source" in My Documents folder.
```
cd C:\Users\<username>\Documents\
mkdir source
cd source
```
3. Once there pull down the repository using the git clone command.  

```
Refer to breakout room handout for git clone
```

### Outcome
![image](https://user-images.githubusercontent.com/68767923/190292247-b53ceba0-8ec3-45a8-94ee-90369b9d86e9.png)

This will create a folder called "cloud-bootcamp-2022-sept" containing all the code needed to run the labs.  The source code in a .tf file format will be downloaded to separate folders containing the files for lab1b and lab1c:

## Azure Login

1. Next ensure you authenticate your powershell terminal to the Azure cloud service using the following command

```
az login --tenant <tenant ID from breakout room handout>
```

# Lab Instructions
Please read the lab instructions carefully. Syntax and capitilisation matter so please ensure you edit the documents correctly.


1. Next we need to initialise the folder containing the lab1a source code. This will read the first part of the "**treasure_hunt.tf**" file and look for the Provider section and download all the requirements to interact with Azure. Type the following in your powershell session after you have navigated to the folder containing terraform file.

Navigate to the folder where you have the lab1b source file:

```
cd .\cloud-bootcamp-2022-sept\lab_1\lab_1b\
```
Run the following command:

```
terraform init
```

This will instruct the terraform application to parse the "**treasure_hunt.tf**" file and determine the cloud platform provider API to use.

![image](https://user-images.githubusercontent.com/68767923/190292329-d398f4ce-b72a-4545-a552-565742ddf36a.png)

2. next we use the Terraform Plan to see what changes will be executed to our cloud platform before we apply any changes
```
terraform plan
```
![image](https://user-images.githubusercontent.com/68767923/190289919-4295b46d-7fc3-4fe6-9875-9bf47ff751b0.png)

3. Running ***terraform plan*** will generate an output with errors as per the image above.  This is expected as the source file hasn't been updated  with the attributes that you want to use and there are syntax errors in the source code which need to be fixed.  Therefore the next step will be to open the source file using Visual Studio Code and edit the attributes. The purpose of the **treasure hunt** exercise is to hunt down the attributes that will allow you to run the **terraform plan** command successfully. Open the file called "**treasure_hunt.tf**" located in "lab_1 > lab_1b" in Visual Studio Code:
![image](https://user-images.githubusercontent.com/68767923/190289983-8ca69f16-6ff5-498d-9fe8-3aeaafaae0a2.png)

4. Update the ***treasure_hunt.tf*** source file to fix all the errors.  You will need to run **terraform plan** multiple times to find all the errors.  **Hint** some of the attributes you need to update can be used from lab1a or there may already be directions in the code on what you need to replace. If you get stuck, scroll down below and review the **cheat sheet** section for further suggestions.  

![image](https://user-images.githubusercontent.com/68767923/190290055-851cfa30-bbc6-4a4c-bd0c-696410240d8f.png)

5. When all the source code syntax errors are fixed you will get an output similar to this when running ***terraform plan*** and without any error messages describing what terraform will do in Azure:
![image](https://user-images.githubusercontent.com/68767923/190290114-e5309ee4-b0af-4ec2-a51b-9e855fef64fd.png)

6. If you see the above output with no errors you are ready to deploy. Note: that successfully running the **terraform plan** command does not always result in the code deploying successfully as there could be run time errors in Azure. Use the terraform apply command to apply your changes to the cloud. Answer yes when prompted

```
terraform apply
```

![image](https://user-images.githubusercontent.com/68767923/190290198-e0d913f3-2ffb-43a0-b93b-0429be85671b.png)

this will take a few minuets to deploy. Once completed you should now see a new VM in your Resource group.

![image](https://user-images.githubusercontent.com/68767923/190292393-b56e9469-3a06-498b-ba79-13df1dc10f4d.png)

![image](https://user-images.githubusercontent.com/68767923/190290278-e6870a3e-fd2f-4ed2-91cb-c216574f42fd.png)

Congratulations! you have just launched your first infrastructure in code!

Click [here](../wiki/Lab-1c-Launching-multiple-Azure-VM-using-Code) to go to Lab 1c



# Cheat Sheet

## Editing your Infrastructure as code file

1. Within the **treasure_hunt.tf** file you will see resources with place holder values marked between a less than or greater than symbol "**<** **>**"
2. Modify the values based on the descriptor. Ensure to remove the less than or greater than symbols and save the file once updated

For example:
```
resource_group_name             = "<LAB 1A RESOURCE GROUP NAME>"
```
in this example fill in the resource group name you used in the first lab. In my case it will be "**rg_tt01**"
```
resource_group_name             = "rg_tt01"
```
1. Continue through the entire file replacing these values. Use the Azure portal to find these values e.g. Click on the Resource Group created in Lab1a and click on the **JSON View** since the web portal will not show all the resource details. 
![image](https://user-images.githubusercontent.com/68767923/190290392-b497ec34-a791-4289-ab30-57201c651622.png)
