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

[[/.attachments/image-7e74153c-4365-4f9d-84ee-118ed38df34d.png]]

2. Next add a custom message in the HTML file. **Ensure you add your name in the text** so we can identify it later

[[/.attachments/image-54046575-eee6-459c-8cdb-db45ef21ee54.png]]

3. Save this file and open your terminal and CD to the lab3a directory

```
cd source/ey_cloud_fundamentals/lab_3/lab_3a/
```

[[/.attachments/image-0f034a63-44bd-4e1a-a3ef-77e8a5c9d39a.png]]

4. Now let's use docker to build a new container image. In this directory a dockerfile has already been created which will take your intex.html and pull it into the container image. Build the image with the following command

```
docker build -t <your name>_web .
```
[[/.attachments/image-97ca4f23-b572-4fbc-89a2-670c74a51f2b.png]]

GREAT! you have just built a container with the web file you have modified. Now let's run it

5. Run your container image with the following command

```
docker run -d -p 8800:80 <your name>_web
```
_Translation for the command: docker run -d (detached) -p (expose port 80 from the container to port 80 on my network) image name_

[[/.attachments/image-ef43cdff-3292-4713-b353-8ca4ab93bf8e.png]]


6. Run the following command to see if the container is running

```
docker ps
```

[[/.attachments/image-1d153f90-73bc-4ea4-ab19-f26fb3013cd6.png]]

looks like the image is running.

7. Now open a web browser to see your live website

Open a web browser and type in the address http://localhost:8800

[[/.attachments/image-1cdf2fcc-fab6-454f-9cbf-ab8fa4d81fdf.png]]

## Publishing your container for others to use
Now that you have a working container we can now share this with our mates!

### Container cleanup
Before we do that let's clean up and stop our current container.
1. See all containers running by using the following command

```
docker ps
```
[[/.attachments/image-ba798e19-9d55-4c09-aa68-a971bb3ce737.png]]

let's kill this container by using the docker kill command and the container ID found on the left of the image name

```
docker kill <container ID>
```
[[/.attachments/image-17eb4bec-ed9f-48b1-b3ca-95ca7306884d.png]]

All clean!
[[/.attachments/image-8c3f459b-1aa1-41f7-bf3e-b556a0cd82e3.png]]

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

[[/.attachments/image-61a214cd-ece1-4022-bee6-fc0a45e6954c.png]]


4. Now let's push our container to the registry

```
docker push acrcloud101lab03.azurecr.io/<image name>
```

[[/.attachments/image-91444593-4e98-40aa-8f82-219e734c4644.png]]

Great! now others can pull down your image and run it. To see all the images available in the register use the following command.

[[/.attachments/image-b4028dc9-2ebf-441e-b489-7e30d8f687eb.png]]

## running your mates container
Let's try running one of your mates containers

1. Use the following command to run one of the containers from the list of images in the previous step
```
docker run -d -p 80:80 acrcloud101lab03.azurecr.io/<image name>
```
[[/.attachments/image-49e748ef-436e-4348-920c-10ce0bb4c54f.png]]

Open a web browser and type in the address http://localhost

and you should see your mates container!

[[/.attachments/image-b8631779-5ff5-4d2b-a0a8-1bdac0c10077.png]]

***Lab3a Completed!*** 