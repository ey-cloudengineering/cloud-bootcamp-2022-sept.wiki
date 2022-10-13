[[_TOC_]]

# Learning Objectives
- Introduction to Containers and Azure Container services


# Required before getting started
- [ ] Access the Azure Portal < See handout>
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
3. If asked, reboot the VM by clicking "Restart" in the Azure Portal VM page
4. Install Docker `choco install docker-desktop`
5. Restart the Lab Environment. Docker Desktop should start upon login, otherwise it can be started manually.

# Lab Setup

## Pull down the latest code

1. Open a PowerShell terminal (Terminal on Mac)
2. Navigate to where you pulled down the terraform files from the previous exercise
```
cd Documents\source\cloud-bootcamp-2022-sept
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
cd lab_3\lab_3a\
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

![image](https://user-images.githubusercontent.com/68767923/195484286-84cf0775-3719-4937-a8f3-ab4b14936a6e.png)

4. Now let's use docker to build a new container image. In this directory a dockerfile has already been created which will take your index.html and pull it into the container image. Build the image with the following command

```
docker build -t <your name>_web .
```
![image](https://user-images.githubusercontent.com/68767923/195484196-adb5fb81-8325-4e90-8d63-bd70d48156ad.png)

GREAT! you have just built a container with the web file you have modified. Now let's run it

5. Run your container image with the following command

```
docker run -d -p 8800:80 <your name>_web
```
_Translation for the command: docker run -d (detached) -p (expose port 80 from the container to port 80 on my network) image name_

![image](https://user-images.githubusercontent.com/68767923/195486077-21f12747-4eb5-4fb3-977e-7e8cea0ee7a7.png)



6. Run the following command to see if the container is running

```
docker ps
```

![image](https://user-images.githubusercontent.com/68767923/195484404-b820d3b8-b49d-40d4-bce6-ada29679f0ae.png)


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
![image](https://user-images.githubusercontent.com/68767923/195484481-2218deae-7420-4a8a-8312-935615ed0afc.png)

let's kill this container by using the docker kill command and the container ID found on the left of the image name

```
docker kill <container ID>
```
![image](https://user-images.githubusercontent.com/68767923/195484550-8d3771ee-b3f5-4c5e-93c3-2cdc6effec91.png)

All clean!

![image](https://user-images.githubusercontent.com/68767923/195484632-f9726b1f-d013-4bdb-a55b-3ee2b5f3108d.png)


2. Now let's login to azure and the container register
```
az login -t <tenent_id>
```
```
az acr login -n acrcloud101lab03
```

"acrcloud101lab03" is the name of the container register we created for this lab


Good. Let's continue...

3. Tag the container the with the following command so that it will be sent to the container register in Azure

```
docker tag <image name> acrcloud101lab03.azurecr.io/<image name>
```

![image](https://user-images.githubusercontent.com/68767923/195485089-3fa318cc-6d21-4b0e-83c9-e998a2f6fc2f.png)


4. Now let's push our container to the registry

```
docker push acrcloud101lab03.azurecr.io/<image name>
```

![image](https://user-images.githubusercontent.com/68767923/195485188-577df1f8-e115-48da-a9b0-74deca9f6e05.png)

Great! now others can pull down your image and run it. To see all the images available in the register use the following command.

![image](https://user-images.githubusercontent.com/68767923/195485268-f5731578-90c1-44bc-b4b3-f59a6a9c2d0f.png)

## running your mates container
Let's try running one of your mates containers

1. Use the following command to run one of the containers from the list of images in the previous step
```
docker run -d -p 80:80 acrcloud101lab03.azurecr.io/<image name>
```
![image](https://user-images.githubusercontent.com/68767923/195485361-d9f5cddf-7092-4f88-acc7-45dfa17c3f07.png)

Open a web browser and type in the address http://localhost

and you should see your mates container!

![image](https://user-images.githubusercontent.com/29214831/194841055-389cdb0c-0a30-439e-9224-e33896f4772f.png)


***Lab3a Completed!*** 