[[_TOC_]]

# Learning Objectives
- Introduction to Kubernetes Clusters


# Required before getting started
- [ ] Access the Azure Portal https://portal.azure.com/e12afd70-6ec4-47df-8300-a42b0a0870e8
- [ ] Lab Environment VM. The environment was created as part of day 1 Lab. https://github.com/ey-cloudengineering/cloud-bootcamp-2022-sept/wiki/Creating-Lab-Environment
- [ ] WSL and Docker Desktop Installed
- [ ] Personal Resource Group. The steps to create resource group can be found in previous lab instructions


# Lab Overview
The Primary goal for this lab is to get you familiar with basic Kubernetes constructs and how these build upon the fundamentals of cloud.  The next step on the journey is to create a cluster to be managed using Kubernetes.

This lab will link the concept of VM and Networking with the Concept of Kubernetes by creating a Single Node Kubernetes Cluster via the UI. Have them choose a VM size.

# Lab Setup
This lab will be completed using the Azure Portal GUI.  Please make sure you can connect to the portal.


# Lab instructions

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

## Create an Azure Kubernetes Cluster

1. Click on **Create a resource** in the Azure Portal Home page

[[/.attachments/image-93e2de3d-2dbd-436c-9ec4-b18fbc608cff.png]]

2.  Click on **Create** under ***Kubernetes Service***

[[/.attachments/image-26bcad0d-2d4b-4a2b-9d1d-ce2066c4b2cf.png]]

3.  Under **Resource Group** select the resource group you created from previous labs.  For region select ***Australia East***.  For the **Kubernetes cluster name** use ***aks-c101-lab3-<your initials><2 digit number>***. Use the 'Dev/Test' preset as we won't be needing the full compute capacity

![image](https://user-images.githubusercontent.com/29214831/194739837-e71903d0-7397-4e97-bcc8-a45e3ada4e3c.png)

4.  Leave default settings for ***Node pools*** and proceed to next screen

![image](https://user-images.githubusercontent.com/29214831/194739866-c1cad71d-701d-433d-b1d7-374a112bb295.png)

5.  Leave default settings for ***Access*** and proceed to next screen

![image](https://user-images.githubusercontent.com/29214831/194739892-92b43f3d-db8a-4371-8c94-3076d68e76f7.png)

6.  Under ***Networking*** select network configuration, DNS name prefix and ***network policy*** as **Calico**

![image](https://user-images.githubusercontent.com/29214831/194739918-c4cdfec7-11a4-4a27-93df-d5dbfc409f23.png)

7.  Under ***Container registry*** select 'acrcloud101lab03'

![image](https://user-images.githubusercontent.com/29214831/194740145-0a49c462-4347-476a-be0c-42c8019d7673.png)

8.  Leave ***Advance*** and ***Tags*** and proceed to the next screen

9.  Review details of the Kubernetes cluster and if all okay click on **Create**

10.  Wait as all the dependent components and the kubernetes cluster is created.  Make sure there are no errors creating any of the objects and matches the list below.

***Lab3b Completed!***  You will be using the Kubernetes Cluster for practical reasons in the next lab.


