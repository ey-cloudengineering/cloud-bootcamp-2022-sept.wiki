[[_TOC_]]

# Learning Objectives
- Introduction to Containers and Azure Container services


# Required before getting started
- [ ] Access the Azure Portal https://portal.azure.com/e12afd70-6ec4-47df-8300-a42b0a0870e8
- [ ] Lab Environment VM. The environment was created as part of day 1 Lab. https://github.com/ey-cloudengineering/cloud-bootcamp-2022-sept/wiki/Creating-Lab-Environment 

# Lab Overview
In this lab we will give you hands on experience building a simple website in a docker container. 

The objective:
- Modify your website files
- Package this website into a container image
- Run the container locally
- Tag the container
- Publish the container into a registry for others to use
- Pull down a container image from one of your classmates
- Run your classmates container locally

# Install Docker Desktop
Follow these steps to install Docker Desktop on your Lab Environment

1. Open a PowerShell terminal as Administrator
2. Install WSL: `wsl --install -d Ubuntu`
3. Install Docker `choco install docker-desktop`
4. Restart the Lab Environment. Docker Desktop should start upon login, otherwise it can be started manually.

# Lab Setup

## Pull down the latest code

1. Open a PowerShell terminal (Terminal on Mac)
2. Navigate to where you pulled down the terraform files from the previous exercise
```
cd Users\tishan.thenuwara\Documents\source\ey_cloud_fundamentals
```
3. Update the repository by issuing a git pull to download the latest code
```
git pull
```
<span style="color:blue;"> note: if you have modified any content you may need to issue the following command to stash your changes with the commands below</span>

```
git stash
```
then
```
git pull
```
4.  and open the lab_3a folder.
```
cd Users\tishan.thenuwara\Documents\source\ey_cloud_fundamentals\lab_3\lab_3a\
```


# Lab instructions

## Creating your first container
1. open the fill called "index.html" in Visual Studio Code

![image](https://user-images.githubusercontent.com/29214831/194840569-b6682379-ca04-436c-ae50-ca06e17deac4.png)

2. Next add a custom message in the HTML file. **Ensure you add your name in the text** so we can identify it later

![image](https://user-images.githubusercontent.com/29214831/194840620-f31d24d0-498e-4412-a7cd-cbdd15e762a1.png)

3. Save this file and open your terminal and CD to the lab3a directory

```
cd source/ey_cloud_fundamentals/lab_3/lab_3a/
```

![image](https://user-images.githubusercontent.com/29214831/194840663-e2eca1dc-e097-4ffb-afca-a3a85c3c3084.png)

4. Now let's use docker to build a new container image. In this directory a dockerfile has already been created which will take your index.html and pull it into the container image. Build the image with the following command

```
docker build -t <your name>_web .
```
![image](https://user-images.githubusercontent.com/29214831/194840709-14786903-4a1f-4299-bfa7-a8f0caac2894.png)

GREAT! you have just built a container with the web file you have modified. Now let's run it

5. Run your container image with the following command

```
docker run -d -p 8800:80 <your name>_web
```
_Translation for the command: docker run -d (detached) -p (expose port 80 from the container to port 80 on my network) image name_

![image](https://user-images.githubusercontent.com/29214831/194840759-b708adc2-95de-4f9e-b401-4b87d9e09962.png)



6. Run the following command to see if the container is running

```
docker ps
```

![image](https://user-images.githubusercontent.com/29214831/194840777-90c8b684-77d7-4fd8-a274-191b2db9bad7.png)


looks like the image is running.

7. Now open a web browser to see your live website

Open a web browser and type in the address http://localhost:8800

![image](https://user-images.githubusercontent.com/29214831/194840804-1bf6f95a-7aef-42b5-ad6c-8e9f91090158.png)

## Publishing your container for others to use
Now that you have a working container we can now share this with our mates!

### Container cleanup
Before we do that let's clean up and stop our current container.
1. See all containers running by using the following command

```
docker ps
```
![image](https://user-images.githubusercontent.com/29214831/194840845-1ad59a0a-98ed-41c3-be01-b25b1d26b87f.png)

let's kill this container by using the docker kill command and the container ID found on the left of the image name

```
docker kill <container ID>
```
![image](https://user-images.githubusercontent.com/29214831/194840875-e9794d59-6c04-4ec4-aa1c-3d41cb82777f.png)

All clean!
![image](https://user-images.githubusercontent.com/29214831/194840893-ffdfb094-0182-47fd-b819-65c9c053e85b.png)

2. Now let's login to azure and the container register
```
az login -t e12afd70-6ec4-47df-8300-a42b0a0870e8
```
```
az acr login -n acrcloud101lab03
```

"acrcloud101lab03" is the name of the continer register we created for this lab


Good. Let's continue...

3. Tag the container the with the following command so that it will be sent to the container register in Azure

```
docker tag <image name> acrcloud101lab03.azurecr.io/<image name>
```

![image](https://user-images.githubusercontent.com/29214831/194840933-87cf3ea6-8dd2-4dc7-b03f-c8bc1bb345ef.png)


4. Now let's push our container to the registry

```
docker push acrcloud101lab03.azurecr.io/<image name>
```

![image](https://user-images.githubusercontent.com/29214831/194840952-3cd47811-9632-4ef9-a029-0e9a482703b8.png)

Great! now others can pull down your image and run it. To see all the images available in the register use the following command.

![image](https://user-images.githubusercontent.com/29214831/194840978-9a981751-1a26-4cde-b7b3-2471ce34f239.png)

## running your mates container
Let's try running one of your mates containers

1. Use the following command to run one of the containers from the list of images in the previous step
```
docker run -d -p 80:80 acrcloud101lab03.azurecr.io/<image name>
```
![image](https://user-images.githubusercontent.com/29214831/194841027-0f568af1-2dc8-4b97-83cc-b98fe4edeb3a.png)

Open a web browser and type in the address http://localhost

and you should see your mates container!

![image](https://user-images.githubusercontent.com/29214831/194841055-389cdb0c-0a30-439e-9224-e33896f4772f.png)

***Lab3a Completed!*** 