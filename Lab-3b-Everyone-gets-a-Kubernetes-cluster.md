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

[[/.attachments/image-ddd47410-2052-4baf-88a9-1a406cb12ffc.png]]

10.  Wait as all the dependent components and the kubernetes cluster is created.  Make sure there are no errors creating any of the objects and matches the list below.

[[/.attachments/image-b66898e7-ed61-4d0a-b731-ecb453f71284.png]]

***Lab3b Completed!***  You will be using the Kubernetes Cluster for practical reasons in the next lab.


