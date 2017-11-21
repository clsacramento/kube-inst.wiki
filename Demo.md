# Kubernetes Demo

Before starting with Kubernetes, some Docker basics...

## Build and run your first app locally

Source: https://docs.docker.com/get-started/part2/#build-the-app

### Create a Docker image of simple app
Create a directory to create the required files:
~~~
mkdir firstapp
cd firstapp
~~~
Create a Dockerfile with the following content:
~~~
# Use an official Python runtime as a parent image
FROM python:2.7-slim
# Set the working directory to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
ADD . /app
# Install any needed packages specified in requirements.txt
ENV https_proxy http://172.16.1.5:8080
RUN pip install -r requirements.txt
ENV https_proxy ""

# Make port 80 available to the world outside this container
EXPOSE 80

# Define environment variable
ENV NAME World

# Run app.py when the container launches
CMD ["python", "app.py"]
~~~

Add a file with the app code, app.py:
~~~
from flask import Flask
from redis import Redis, RedisError
import os
import socket

# Connect to Redis
redis = Redis(host="redis", db=0, socket_connect_timeout=2, socket_timeout=2)
app = Flask(__name__)

@app.route("/")
def hello():
    try:
        visits = redis.incr("counter")
    except RedisError:
        visits = "<i>cannot connect to Redis, counter disabled</i>"
    html = "<h3>Hello {name}!</h3>" \
           "<b>Hostname:</b> {hostname}<br/>" \
           "<b>Visits:</b> {visits}"
    return html.format(name=os.getenv("NAME", "world"), hostname=socket.gethostname(), visits=visits)

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80)
~~~

Create a file with the app dependencies, requirements.txt
~~~
Flask
Redis
~~~

Check the files created:
~~~
$ ls
Dockerfile app.py requirements.txt
~~~

## 1) Container Placement

This the main use case for kubernetes: the ability to define a state that a system should be running, and let kubernetes take care of making it happen.

To do that, when we deploying an application, we will define a series of requirements for that application and apply then to kubernetes. We will then check how these gets done on kubernetes.

First very basic app. Let's start with the dashboard.

### Connect to the dashboard:
    http://k8s.galwaycoe.org:8080/ui

	--> Click on nodes

This is the cluster I have deployed. It is running on baremetal, it is running on some vms on openstack but the installation was done as if it was bare metal.

This addres 172.16.108.64 is my master (k8s-1) and as you can see I have for k8s workers on this cluster: k8s-2 to k8s-5

### Deploy basic App

So let's go ahead and deploy a very basic app with the UI.

	--> click + CREATE

App name: firstapp
Container image: clsacramento/go-env
Service: external ports 6780 and 6780
Environment variables: PORT=6780

Deploy

Refresh few times until it is running

Go to the deployments, then to replicaset.
	In there find the Node Port given to the service

~~~
$ kubectl get svc -l app=firstapp
NAME       CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
firstapp   10.254.174.89   <pending>     678:30028/
~~~

Connect to the host on that port: http://apps.k8s.galwaycoe.org:30028

The app is very simple, it just shows the environment variables of the container.
A few things to check:
	The PORT variable, that was set with the value we specifed on the creation
	Some golang variables because the app is written in go
	Some common linux variables such as PATH and HOME
	Some kubernetes injected variables that will faciliate the communication between different applications

And that is it, we have an app running, kubernetes scheduled it to a node with the requested resources. Let's just check it from the CLI

# 2) Self-healing

Although this is all very much related, we will start to have a look now at how these states definitions translates to some of k8s self-healing capabilities

SSH to the master:
	--> ssh -i ~/mydata/projects/stackato/hos/stackato.pem -l centos 172.16.108.64

	--> ssh -i Desktop/stackato.pem -l centos 172.16.108.64


	kubectl get pods -o wide
	kubectl describe pod -l app=firstapp
		# look for the Controller ReplicaSet on the outpu
	kubectl describe rs -l app=firstapp
		# the rs created the pod
	kubectl describe deployment -l app=firstapp
		# and the deployment created the rs
	kubectl describe svc -l app=firstapp
		# the service is managed apart. Deleting the deployment wont delete the service nor the opposite. So I can delete this app and create a new one that use this same service for the same port mappings.

	- Now let's check some other things:
	What happens when we delete a pod? kubectl get pods; kubectl delete pod -l app=firstapp;kubectl get pods
	kubectl get pods
	# kubernetes will restart this pod
	What if node goes down? 
		kubectl get pods -o wide
		ssh -i key.pem <node>
		Go to https://openstack.lab/project/instances/ and shut off node
                --> https://hos.galwaycoe.org/project/instances/

	# Kubernetes will detect the node die and migrate the pod... But this scheduling may take 5 minutes or so after detection, but is configureable

	So here, I should find something to talk about to spend the 5 minutes so we can check the pod migration


## Horizontal Scaling

To begin with, we shouldnt even been impacted by pod deletin or node shutoff if we were running multiple instances of the application.

So lets scale our app to get some redundancy.

	--> back to dashboard: http://k8s.galwaycoe.org:8080/ui
		on workload, click on the options for the deployment and click edit/view yaml
		update replicas from 1 to 2 and update
		refresh and notice 2 pods running now

		Go back to the page where the app was opened and show the HOSTNAME variable.
		With kubectl show this corresponds to the name of the pod
		with curl it is easier to see: curl http://apps.k8s.galwaycoe.org:30028/ | grep HOSTNAME
		
## Horizontal Auto Scaling

https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/

## Configmaps

https://kubernetes.io/docs/tutorials/configuration/configure-redis-using-configmap/