# Curiosity Report: Kubernetes (K8s)

I first heard about Kubernetes this summer while some coworkers were joking around about some different technologies and continued talking about Kubernetes. From their conversation, I didn’t gather much about what it actually does and ended up forgetting about it. It wasn’t until I was in class talking to one of my friends recently that she mentioned it that I decided it was time for me to stop feeling left out of the conversations about Kubernetes.

## Overview of Kubernetes

Kubernetes is kind of like the next logical step in technology after learning about Docker containers. Docker allows you to package and run your app inside a container, while Kubernetes allows you to run it in 50 containers, keep them healthy, and update them without downtime. This protects websites from failing machines and provides a few things like self-healing servers, scaling, rolling updates, and load balancing.

* Self-healing: When a server goes down, Kubernetes knows how many you should have running and starts up a new one (or many, depending on how many went down).
* Scaling: If you need more servers in use, Kubernetes handles adding in more.
* Rolling Updates: Updates roll out gradually by server, guaranteeing that there are always 75% of servers working.
* Load balancing: Keeps traffic spread across healthy servers, so one server is never overloaded.

In order to understand the need for Kubernetes, it is important to understand that many medium to big scale web applications require multiple machines to run efficiently. One example that I walked through with Claude while learning about it is DoorDash. A large-scale company like DoorDash most likely uses different servers for different parts of their website - orders, payments, maps, notifications, etc. Each one of these servers needs to either be manually set up for deployment or use a container image to get the information needed for deployment. Kubernetes can manage these servers and keep the container image consistent across servers using the methods listed previously.

With my DoorDash example, it would be important that those servers stay up and running exactly the way they should. In my tests, I got to see the way that it would handle any issues so that a system like DoorDash can survive.

## Experiment

I used Claude to teach me how to use Kubernetes to run up several containers of JWT Pizza. I was able to run the following command to watch the pods as they changed and updated throughout my testing.

```bash
kubectl get pods -w
```

Some of the simple tests I did include deleting pods, scaling, updating, deploying bad updates, and health probing. With each test, the containers cleaned themselves up to exactly what they should be. When I deleted a pod, Kubernetes replaced it with a new one, so that it would be at exactly the count it should be at. When I scaled up from two to six pods, I watched as more were created and deployed.
Here is the deployment yaml file I used.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

![Screenshot](kubernetes.png)
The really cool one was updating. When you update a container, there are limits set to how many pods can be updated at a time. This creates a rolling update effect and saves you when a bad deploy is set in place. When I did test the bad update, it update 25% at a time, ensuring that 75% was always working. Then a bad update can be fixed before rolling out again.

The last test I did was health probing. A health probe is a check Kubernetes runs against a container on a schedule to decide whether it’s okay. I added a liveness probe to my nginx deployment that made an HTTP request to the container every 3 seconds, and I pointed it at a path that doesn’t exist on purpose. Since the check kept failing, Kubernetes decided the container was unhealthy and restarted it.

Overall, Kubernetes was a really cool tool to learn about and I can definitely see how it will be a very useful tool in the workforce. When I started, I initially only realized that it would be helpful in testing, but after researching, I can now see that this is amazing in all stages of deployment.
