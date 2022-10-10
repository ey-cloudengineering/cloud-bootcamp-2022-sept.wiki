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
[[/.attachments/image-1c36c4cd-f14b-4c54-9b84-c218dd627c72.png]]

5. Copy and paste the commands shown in the pop out into your Command Line Interface (CLI) using Powershell or Terminal
[[/.attachments/image-a4565036-a571-44d9-9f35-c4da4cf5f200.png]]
[[/.attachments/image-22f90944-61fc-45ff-bd70-4b1cdeee7c21.png]]
## Create a Namespace

Namespaces are a grouping construct. All objects are either Cluster or Namespace scoped.

1. Using your CLI create a namespace using your initials like in previous labs

```
kubectl create namespace lab3-<initials##>-01
```
[[/.attachments/image-14d9ae18-0dff-4daa-9a3a-9dc7c2e73741.png]]

> **Did you know?** Most Kubernetes objects have a short form name. You can you `ns` instead of `namespace` in the above command

2. Switch to the newly created namespace for all future commands

```sh
kubectl config set-context --current --namespace=lab3-<initials>-01
```
[[/.attachments/image-31bf6aa2-467a-434c-9c42-426068e8170f.png]]

> **Tip:** If you don't switch the context, you will have to enter the namespace in every subsequent command

3. Confirm your current context

```sh
kubectl config get-contexts
```
[[/.attachments/image-0525ade9-4a00-4d9c-b3f2-b52ffe45bf63.png]]

## Deploy the application and configure networks

### Create a Pod

We need to describe the object that we want created, in this case its a Deployment of a Pod containing our Mario container.

1. Open the file called "deployment.yaml" located in "lab_3 > lab_3c" in Visual Studio Code

2. Modify the place holder values marked between a less than or greater than symbol `< >`

3. Run the following command to create the Deployment in your namespace

```sh
kubectl apply -f deployment.yaml
```
[[/.attachments/image-af232530-add6-4db8-b8d5-a3406ca1cb4f.png]]

> **Tip:** learn more about default labels [here](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)

4. Make sure the Pod was created

```sh
kubectl get pods -w
```
[[/.attachments/image-e0becbdc-1413-4ac1-ba06-7077d3b09160.png]]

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
[[/.attachments/image-1e419c45-8ba2-4f34-8c90-2acb35f8fa70.png]]

2. Confirm the service exists
```sh
kubectl get svc -l 'app.kubernetes.io/name=mario'
```
[[/.attachments/image-5ba5bc17-e363-4039-8d35-0da2d51156b8.png]]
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
[[/.attachments/image-4a2b6ecc-f463-4aa0-959b-f7664cfc379c.png]]

2. Confirm the objects have been created. It may take some for the ExternalIP to appear. Keep checking until you see one for the LoadBalancer.

```sh
kubectl get service -n nginx
```
[[/.attachments/image-539e12d6-7a17-4719-8bee-2015b78e7223.png]]


### Verify Access

1. Verify that your ingress now has an address assigned. This is because the Ingress Controller has picked up your definition and applied it.

```sh
kubectl get ingress -l 'app.kubernetes.io/name=mario'
```

[[/.attachments/image-36088f7a-09eb-48cd-bb2f-2975baba7a87.png]]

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