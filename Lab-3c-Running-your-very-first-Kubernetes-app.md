[[_TOC_]]

# Learning Objectives
- Introduction to Kubernetes Pods, Services, and Ingresses
- Understanding of Kubernetes networking and architecture

# Required before getting started
- [ ] Access the Azure Portal https://portal.azure.com/e12afd70-6ec4-47df-8300-a42b0a0870e8
- [ ] Lab Environment VM. The environment was created as part of day 1 Lab. https://github.com/ey-cloudengineering/cloud-bootcamp-2022-sept/wiki/Creating-Lab-Environment
- [ ] Kubernetes cluster created from Lab 3b

# Lab Overview
The Primary goal for this lab is to get you familiar with basic Kubernetes constructs and how these build upon the fundamentals of cloud.

# Lab Setup

## Refresh Git
First we need to setup your workstation for the lab environment. This will require you to install tools and download content from the Azure DevOps GIT repository. Before proceeding please ensure you have successfully installed all required development tools located in [this](../wiki/Installing-Dev-Tools) guide.

1. Open a PowerShell terminal (Terminal on Mac)
2. Navigate to where you pulled down the terraform files from the previous exercise
```
cd ~\Documents\source\ey_cloud_fundamentals
```

3. Update the repository by issuing a git pull to download the latest code
```
git pull
```
4.  and open the lab_3c folder.
```
cd ~\Documents\source\ey_cloud_fundamentals\lab_3\lab_3c\
```



## Login to Azure via the CLI

```
az login -t e12afd70-6ec4-47df-8300-a42b0a0870e8
```

# Lab instructions

In this lab we will achieve the implementation using Kubernetes constructs by editing YAML files containing Kubernetes objects

## Connect to your Kubernetes Cluster

Using the Kubernetes Cluster from Lab 3b. If you don't have the credentials use the following instructions

1. Navigate to the Azure Portal and log in with your credentials

2. Select your cluster that you created in the prior Lab
![image](https://user-images.githubusercontent.com/29214831/194740526-1a9e3b2d-1ffa-4ba3-9316-35256880f6b3.png)

3. Get the connection details by click 'Connect' in the top ribbon of the cluster
![image](https://user-images.githubusercontent.com/29214831/194841698-0c55580d-21d7-4bc8-84e7-4250cc5bf8cc.png)
5. Copy and paste the commands shown in the pop out into your Command Line Interface (CLI) using Powershell or Terminal
![image](https://user-images.githubusercontent.com/29214831/194841737-335fbc8b-7d8f-4f82-a783-d2722c87ee1a.png)
![image](https://user-images.githubusercontent.com/29214831/194841759-1044296b-866c-418c-8ff3-bf2dc4304f99.png)
## Create a Namespace

Namespaces are a grouping construct. All objects are either Cluster or Namespace scoped.

1. Using your CLI create a namespace using your initials like in previous labs

```
kubectl create namespace lab3-<initials##>-01
```
![image](https://user-images.githubusercontent.com/29214831/194841778-b89c13c3-faf8-415a-8cb5-486565be6a6f.png)

> **Did you know?** Most Kubernetes objects have a short form name. You can you `ns` instead of `namespace` in the above command

2. Switch to the newly created namespace for all future commands

```sh
kubectl config set-context --current --namespace=lab3-<initials>-01
```
![image](https://user-images.githubusercontent.com/29214831/194841816-a40c1d6c-a1b5-4a48-8c3e-e83277d8bc36.png)

> **Tip:** If you don't switch the context, you will have to enter the namespace in every subsequent command

3. Confirm your current context

```sh
kubectl config get-contexts
```
![image](https://user-images.githubusercontent.com/29214831/194841839-8fad3486-71bf-4c3f-b1c8-49619f708142.png)

## Deploy the application and configure networks

### Create a Pod

We need to describe the object that we want created, in this case its a Deployment of a Pod containing our Mario container.

1. Open the file called "deployment.yaml" located in "lab_3 > lab_3c" in Visual Studio Code

2. Modify the place holder values marked between a less than or greater than symbol `< >`

3. Run the following command to create the Deployment in your namespace

```sh
kubectl apply -f deployment.yaml
```
![image](https://user-images.githubusercontent.com/29214831/194841866-6a0acbf3-93df-4184-b055-a3e9208a1db4.png)

> **Tip:** learn more about default labels [here](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)

4. Make sure the Pod was created

```sh
kubectl get pods -w
```
![image](https://user-images.githubusercontent.com/29214831/194841891-00846e29-e6ed-4b94-ac1e-9cb866b01f24.png)

5. Make sure there are 1/1 pods ready and in 'Running' state.  

**Note** running this type of command will put your terminal into a 'watch' state.  Which means it will automatically keep refreshing data until that command is manually stopped.  To exit the command and go back to the command prompt press ***control+c***.  Remember this for further steps in the lab.

## Test Access To The Pod

With certain permissions you can locally connect to a Pod running in a remote Kubernetes cluster, this is called Port Forwarding. In simple terms, this tunnels the traffic from a specified port on your lab environment to the specified port on the specified pod via the Kube-api server, which in a sense, is a temporary gateway between your local port and the Kubernetes cluster.

1. Port forward to the pod locally and see if everything is running as expected using the pod name from the prior section

```sh
kubectl port-forward pod/<pod_name> 8080:8080
```
**Hint**: You will find your pod name from the previous step in the lab

2. Go to your browser and navigate to http://localhost:8080

3. Validate that it runs

## Configure the networking

Similar to how networking exists inside a Cloud and between Virtual Machines, Kubernetes also needs the networking configured. In simplified terms; 
- Services are essentially registering an application for discovery and provide balancing of pods through a virtual IP and internal cluster DNS. 
- Ingresses define the routing and externally expose the service to the world. 

### Define the Service

1. Create the Service. Make sure to modify the placeholder values marked between `< >`.

```sh
kubectl apply -f service.yaml
```
![image](https://user-images.githubusercontent.com/29214831/194841911-d157fb9f-020e-41bb-b113-5e21a544af63.png)

2. Confirm the service exists
```sh
kubectl get svc -l 'app.kubernetes.io/name=mario'
```
![image](https://user-images.githubusercontent.com/29214831/194841933-fd014aa0-0089-4892-941d-ddfbd7e1fe98.png)
> **Hint:** if a Cluster-IP is declared the registration worked.

3. Attempt to port-forward to the service.

```sh
kubectl port-forward svc/mario 8080:80
```

> **Tip:** We are running a very similar command to before, but this time we adjust the command taking into account that its a 'svc' object with a different name and different ports

### Define the Ingress

> **Did you know?** If we had set the Service type to LoadBalancer instead of ClusterIP, we wouldn't necessarily need a defined Ingress as an external LoadBalancer as a Service (LBaaS) through Azure would have been used. This can be handy if you have centralized management of networking.

1. Create the Ingress definition. Make sure to modify the placeholder values marked between `< >`.

```sh
kubectl apply -f ingress.yaml
```

> **Hint:** You can find the service name and port name in the service.yaml file

2. Confirm the ingress exists.

```sh
kubectl get ingress -l 'app.kubernetes.io/name=mario'
```

You will notice that no address has been assigned. This is because we have no Ingress Controller to act upon the Ingress definition to perform the routing and load balancing.

### Install an Application Load Balancer (ALB) as an Ingress Controller

There are many ways to register an Ingress. The default approach when first starting out with Kubernetes is to used the NGINX Ingress Controller. What you implement and how you configure it will change vastly based on your architecture and can become quite complex.

We will install an Ingress Controller using Helm. Whilst we won't dive too deeply into how Helm works, its a great mechanism that bundles up all the YAML files and provides a configuration structure around the values that are needed to perform the installation of an application which usually involve many different objects and dependencies.

1. Install NGINX Ingress Controller using Helm

```sh
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx --create-namespace --namespace nginx
```

> **Did you know?** We could have achieved a similar objective by enabling the AKS Application Gateway Ingress Controller add-on. Most Kubernetes-as-a-Service cloud offerings will offer some form of this.
![image](https://user-images.githubusercontent.com/29214831/194842015-05c03021-c4e5-4fb8-b4a2-9a317cb05b21.png)

2. Confirm the objects have been created. It may take some for the ExternalIP to appear. Keep checking until you see one for the LoadBalancer.

```sh
kubectl get service -n nginx
```
![image](https://user-images.githubusercontent.com/29214831/194842044-4763a659-54ac-43ed-9d84-b1d3f58f5ecb.png)


### Verify Access

1. Verify that your ingress now has an address assigned. This is because the Ingress Controller has picked up your definition and applied it.

```sh
kubectl get ingress -l 'app.kubernetes.io/name=mario'
```

![image](https://user-images.githubusercontent.com/29214831/194842067-f2abe60d-fea2-4645-8a8b-2fd06b933111.png)

2. Take the ExternalIP and put into a browser. 

🎉 Congratulations. You have now used the three base building blocks of Kubernetes and have:
- Installed an ALB
- Defined an Ingress
- Registered a Service
- Deployed a Pod

Let us know your score!

## Cleanup Tear down the pod

Be a good cloud citizen and clean up your objects.

```
kubectl delete -f ingress.yaml
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```