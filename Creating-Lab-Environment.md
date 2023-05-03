This page has instruction to create a personal Virtual Machine (VM) in Azure to perform all labs activities in the Cloud Fundamentals bootcamp.

***Note:*** *These steps only needs to be performed once, the same VM can be used for all subsequent lab activities*

# Login to Azure

Azure portal can be found here: [https://portal.azure.com](https://portal.azure.com)

Once successfully logged in using your normal Work login account, the following screen should be presented:

![image](https://user-images.githubusercontent.com/68767923/190286254-40859b28-b77c-4521-a85a-5ee5067a2931.png)

1. Ensure the current directory is as per the Breakout Room handout.
2. Search for *'dtl-cloud101-core-syd-01'* in the quick search box, then select the first available result

![DevTestLab_Search](https://user-images.githubusercontent.com/29214831/189554948-f63de297-8857-464f-8551-f09cc7b5ef65.png)

# Create Lab Environment

Azure DevTest Lab allows user to easily create a pre-configured lab VMs. This bootcamp will not go through this Azure resource type in any detail, but more information on DevTest Lab can be found [here](https://docs.microsoft.com/en-us/azure/devtest-labs/devtest-lab-overview) 

![image](https://user-images.githubusercontent.com/68767923/190286467-30203bc6-e3e1-48dd-b028-fb2b8d330d20.png)

1. Select 'Add' to create a new lab VM
2. Select the only available base *'cloud101-devtestlab'*
3. Enter the Virtual Machine Name in the following format: vm-c101-[2 letter initials][any 2 digit number between 00 to 99]
4. Enter your desired User name.
5. Enter your desired Password. 
The password must contain at least 3 of the following character classes: 
* lower case letter 
* upper case letter
* number
* special character.

***Note: This password are not recoverable.***

5. Select 'Change Size' to change the pre-selected VM size. Choose *D2s_v3* from the available list. *Note: This is the only permitted VM size for this environment*
6. Select *Create* to begin the process. 
7. Click on *My virtual machines* on the left to view the status of your new Virtual Machine. The status will be creating and this process can take up to 15 minutes to complete, see the below recommended reading material while you wait
* https://docs.microsoft.com/en-us/azure/bastion/bastion-overview
* https://docs.microsoft.com/en-us/azure/azure-portal/azure-portal-overview
* https://docs.microsoft.com/en-us/azure/developer/intro/azure-developer-create-resources

# Connecting to your Lab VM

The lab VM has been created in a secure network and are not visible to the public internet. To connect to your newly created VM, we will be using Azure Bastion. 

1. Search for your own personal VM by its name (as specified in the above steps) using the quick search text box, and select the *Virtual Machine* result.

2. Make sure the status is Running. If not, click Start and wait for the virtual machine to start.
![image](https://user-images.githubusercontent.com/68767923/192943023-811741bc-b74a-4a4c-8483-57b970327b5d.png)


3. On the Virtual Machine blade, select *Connect --> Bastion*

![image](https://user-images.githubusercontent.com/68767923/190286652-316251d5-e300-4309-a135-64a7d03fd15e.png)

4. Enter the Username and Password set in the previous section to connect to the VM

![image](https://user-images.githubusercontent.com/68767923/190286713-8b19245f-2c08-4448-8fb4-4a86da2993e6.png)

5. This will open a new tab in your browser which contain a secure Remote Desktop session to your Lab VM.

6. When you log in, open a powershell terminal and run _wsl --update_ command inside. 

![MicrosoftTeams-image (2)](https://user-images.githubusercontent.com/127169479/235819741-90f30a81-d5cb-48b8-9a11-b0bb4018f14d.png)  
  
&nbsp;
 
![Screenshot 2023-05-03 at 11 39 03 am](https://user-images.githubusercontent.com/127169479/235827952-b0d059b3-bd6f-4425-8165-c504ae93c697.png)



