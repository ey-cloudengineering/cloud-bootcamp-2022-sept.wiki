In this lab you will learn the basics of launching an Azure virtual machine (VM). The following instructions will show you how to launch your very first VM in Azure.

[[_TOC_]]

# Learning Objectives
- Authenticating to the Azure Portal
- Familiarisation of the Azure Portal
- Building Blocks of a VM
- Launching a VM using Azure Portal
- Introduction to Launching VM in Code

# Required before getting started
- Install Microsoft Remote Desktop [[Installing Remote Desktop]]
- Configure Azure DevOps Desktop [[Creating Lab Environment]]

# Lab Overview
The primary goal for this lab is to launch a Jump Box using the Azure Portal and establish a remote connection via RDP or SSH. 

# Lab instructions
In this lab you will be launching your first Azure VM using the Azure Portal. 

1. Login to the Azure Portal via *See Breakout Room Handout*

***NOTE: If you receive an error 'You can't get there from here', ensure you try the full link above.*** 

## Create Resource Group
1. Click "**Resource Group**"

![image](https://user-images.githubusercontent.com/68767923/190288095-a3865d6a-28e4-484e-89a0-dce5ed139f19.png)

2. Click "**+ Create**"

![image](https://user-images.githubusercontent.com/68767923/190287380-825207f7-c243-48a8-a000-70a2bb08f25e.png)

3. For Resource Group enter rg-c101-lab01-[region]-[2 letter initials][2 digits], e.g., rg-c101-lab01-mel-tt01.
[[Resource Naming Convention]]

4. For Region select your **assigned region from the lab handout**. (Asia Pacific) Australia Southeast or (Asia Pacific) Australia East

5. Click **Review + create** at the bottom of the screen.

![image](https://user-images.githubusercontent.com/68767923/190287330-bbccd094-ef0d-43b9-8d2e-35624f386133.png)


6. On the next screen you should see a Validation passed message.  If so click on **Create** at the bottom of the screen.

![image](https://user-images.githubusercontent.com/68767923/190287436-f86dcc19-9e34-4d36-99e5-dff5738fd4dd.png)

7. You should see your new Resource Group in the list of Resource Groups.  Congratulations you've created your first Azure object.

![image](https://user-images.githubusercontent.com/68767923/190287593-12b84a9e-dba3-4781-8833-34a43f29f737.png)


8.  Click **Home** to return to the Portal home page

![image](https://user-images.githubusercontent.com/68767923/190287669-8092baa9-4960-463a-88f7-23aff698280c.png)

## Create Virtual Machine
1. Click "**+ Create a resource**"

![image](https://user-images.githubusercontent.com/68767923/190288164-a8427e02-78da-44bb-aa14-8b182b9bfe5b.png)

2. Click "**Create**" under "Windows Server 2019 Datacenter"

![image](https://user-images.githubusercontent.com/68767923/190288189-85494362-9141-4184-a502-39c62002db98.png)

3. Under "Subscription > Resource Group" click on the drop down list and select the Resource Group you created in the previous step ```(for example rg-c101-lab01-mel-tt01.)```
4. Under "Virtual machine name" enter "**vm-c101-<your initials##>lab1a**" ```(for example vm-tt01-lab1a)```
5. For Region please select **assigned region from the lab handout** (Asia Pacific) Australia Southeast or (Asia Pacific) Australia East
6. Leave the default settings for
- Availability options
- Security type
- Image
- Azure Spot Instance
- Size (Standard_DS1_v2)
7. Under "Username" enter "**first.last**" name
8. Under "Password" enter a **unique password** & confirm
9. Under "Public inbound ports" select "**Allow selected ports**" and RDP(3389) from "Select inbound ports"
10. Licensing leave unchecked

The form should now look something like this:

![image](https://user-images.githubusercontent.com/68767923/190287797-d2f5a4a1-ee0a-44b4-ac75-f1f7a0b75890.png)

11. Click "**Next: Disks >**"

## Review Disk Allocation 
1. In the Disk section leave all defaults and click "Next: Networking >"

## Configure Networking
1. Under "Virtual network" select the virtual network created by Azure (usually, a combination of the resource group name that contains the virtual network and ```-vnet```)
2. Under "Subnet" select the default subnet assigned by Azure.
3. Under "Public IP" use the provided public IP address.
4. Ensure that inbound ports is set to "RDP(3389)"
5. Ensure that "Delete public IP and NIC when VM is deleted" is selected
6. Leave everything else default
7. The form should now look something like this:

![image](https://user-images.githubusercontent.com/68767923/190287860-cd824031-2577-4cbf-a50f-2865d0133b35.png)

8. Then click "**Review + Create**"
9. On the next screen click on "**Create**"

![image](https://user-images.githubusercontent.com/68767923/190287989-b77066a1-7b45-48ee-8d61-82bebb23bcbb.png)

10. It will take some time to create the Virtual Machine.  You will be able to see progress on the next screen

![image](https://user-images.githubusercontent.com/68767923/190288040-9afbf205-1abf-418d-9d55-f64c2621dfc6.png)

## RDP Access to your VM
Once deployment has completed find the IP address for your new VM.
1. In the Azure Portal navigate to "Home"
2. Select "Resource Groups"
3. Select the name of the Resource Group you just created (example: rg-c101-lab01-mel-tt01)
4. In the next page select the item listed with the Type of Virtual Machine

![image](https://user-images.githubusercontent.com/68767923/190288354-aaab62f8-8892-4ffe-8d17-cbf3fa7803ac.png)

5. On the Right find "Public IP address"
6. Note down this IP address

![image](https://user-images.githubusercontent.com/68767923/190288420-388470cb-4c90-4ba9-be89-ae0af6217cd6.png)

8. Open **Remote Desktop** app in Windows **on your local Laptop**. Click on the Start Menu and start typing Remote Desktop Connect.

![Remote Desktop Search](https://user-images.githubusercontent.com/127169479/235823636-ca7f9fb3-f679-4c63-b9c8-964f1183e9a2.png)

9. In the app click on Add then PCs

![image](https://user-images.githubusercontent.com/68767923/190288464-d1563de2-2c8b-449a-880e-783324ca63e8.png)

10. Enter the PC name as the IP address (e.g. 10.0.198.12) you noted down as well as a display name.  Then click on the + next to User Account

![image](https://user-images.githubusercontent.com/68767923/190288494-3e2fb576-a15c-471c-b998-511a56756b29.png)


11. Enter the username and password as well as a display name then click on save and save again in the Add a PC screen

![image](https://user-images.githubusercontent.com/68767923/190288656-90366ba5-4432-48ac-b952-2b496957e0bd.png)

12. Double click the PC icon that you just created to connect to the VM

![image](https://user-images.githubusercontent.com/68767923/190288691-ccf48255-e7db-425f-8f45-23b756f7f641.png)

13. When prompted to accept certificate click on connect anyway

![image](https://user-images.githubusercontent.com/68767923/190288703-c3604f9f-f528-4f36-bac8-bf60e5673ac3.png)

14. At the Windows login screen enter the same password you used for the VM earlier and press enter

![image](https://user-images.githubusercontent.com/68767923/190288767-f05be6ae-2212-49a2-827f-a2683eef3b8b.png)

15. You should be able to see Windows inside your Remote Desktop app now

![image](https://user-images.githubusercontent.com/68767923/190288902-eb048212-1680-4206-959a-08447d193594.png)

Congratulations!!! You have manually created your first VM and connected to it!

Click [here](../wiki/Lab-1b-Launching-your-First-Azure-VM-using-Code) to go to Lab 1b
