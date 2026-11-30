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

### Reproduction Steps

These steps run entirely on a local `kind` cluster in Docker, so nothing touches a real deployment. 

**Environment:** macOS, Docker [version], kubectl [version], kind [version]. Check yours with `docker --version`, `kubectl version --client`, and `kind --version`.

#### 1. Setup

1. Start Docker Desktop.
2. Install the tools: `brew install kubectl kind`
3. Create the cluster and confirm it's ready:

```bash
kind create cluster --name curiosity
kubectl get nodes
```

Expected: one node, `curiosity-control-plane`, with status `Ready`.

#### 2. Base deployment

Save this as `deployment.yaml`:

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

```bash
kubectl apply -f deployment.yaml
kubectl get pods
```

In a second terminal, leave this running to watch every change live:

```bash
kubectl get pods -w
```

#### 3. Self-healing

```bash
kubectl delete pod <pod-name>
```

Result: [how long the replacement took, and how its name differed].

#### 4. Scaling

```bash
kubectl scale deployment web --replicas=6
kubectl scale deployment web --replicas=2
```

Result: [which pods were terminated when scaling down].

#### 5. Rolling update

```bash
kubectl set image deployment/web nginx=nginx:1.27
kubectl rollout status deployment/web
kubectl describe deployment web
```

Result: [how old and new pods overlapped, and the `maxSurge` and `maxUnavailable` values shown in the describe output].

#### 6. Bad update and rollback

The "bad update" is an image tag that doesn't exist, so the new pods can never start:

```bash
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl get pods
kubectl get rs
kubectl describe pod <failing-pod-name>
```

Result: the new pods show `ImagePullBackOff` while the old pods keep running [add what you saw: how many old pods stayed up and how many new ones failed]. Kubernetes does not roll back on its own, so to recover:

```bash
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
```

#### 7. Health probe

Add this under the container in `deployment.yaml` (same indentation as `image`). The path `/nope` doesn't exist in nginx, so the probe is guaranteed to fail:

```yaml
        livenessProbe:
          httpGet:
            path: /nope
            port: 80
          initialDelaySeconds: 3
          periodSeconds: 3
```

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl describe pod <pod-name>
```

Result: the `RESTARTS` column climbed to [number] in [time], and the events showed [the probe failure message]. To confirm the fix, change the path to `/`, re-apply, and check that restarts stop.

#### 8. Cleanup

```bash
kind delete cluster --name curiosity
```

Some of the simple tests I did include deleting pods, scaling, updating, deploying bad updates, and health probing. With each test, the containers cleaned themselves up to exactly what they should be. When I deleted a pod, Kubernetes replaced it with a new one, so that it would be at exactly the count it should be at. When I scaled up from two to six pods, I watched as more were created and deployed.

![Screenshot](kubernetes.png)
The really cool one was updating. When you update a container, there are limits set to how many pods can be updated at a time. This creates a rolling update effect and saves you when a bad deploy is set in place. When I did test the bad update, it update 25% at a time, ensuring that 75% was always working. Then a bad update can be fixed before rolling out again.

The last test I did was health probing. A health probe is a check Kubernetes runs against a container on a schedule to decide whether it’s okay. I added a liveness probe to my nginx deployment that made an HTTP request to the container every 3 seconds, and I pointed it at a path that doesn’t exist on purpose. Since the check kept failing, Kubernetes decided the container was unhealthy and restarted it.

Overall, Kubernetes was a really cool tool to learn about and I can definitely see how it will be a very useful tool in the workforce. When I started, I initially only realized that it would be helpful in testing, but after researching, I can now see that this is amazing in all stages of deployment.
