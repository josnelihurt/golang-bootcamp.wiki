# Remote Debugging

Remote debugging with VSCode.

## Problem it pretends to solve

Sometimes happens it is really hard to debug an error when we work with a lot of integrated microservices and when most of them run into a remote and difficult-to-reach kubernetes cluster.

What if we had an easy way to getup all of this environment into an accessible cluster?

## Kubernetes and Minikube (and kubectl)

As we know, Kubernetes  
>"is a portable, extensible, open-source platform for managing containerized workloads and services"
>
<https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/>  
<https://blog.risingstack.com/the-history-of-kubernetes/>

But is not an option (my personal opinion) to take the trouble to manually create and configure the entire Kubernetes ecosystem, which is full of its own microservices, its own networking rules, and all of this has to work like a Swiss watch.

### Minikube, thanks for being there

Fortunately, in July 2016 the k8s team released Minikube, a tool that makes it easy to run Kubernetes locally.

<https://minikube.sigs.k8s.io/docs/>

### kubectl 

kubectl is the CLI to communicate and interact with any Kubernetes cluster, including our local Minikube instance.

<https://kubernetes.io/docs/tasks/tools/>

## Docker and Helm

Docker is the most popular engine for containerizing applications. Even though it provides a platform for deploying and managing running applications, we are going to use the Docker client, which is the primary way to interact with the Docker daemon (dockerd), for our application image creation.
This image will contain all the environment needed to start a **debugging session** of our application running into a container.
Finally, a container is a runnable instance of an image.

<https://docs.docker.com/get-started/overview/>

How are we going to deploy a docker image into our local Kubernetes cluster?  
We are going to run Kubernetes containers using Helm Charts.  

>"Helm is a tool for managing Kubernetes packages called charts."

<https://helm.sh/docs/topics/architecture/>

A Helm Chart not only packages and deploys our docker image application, into it we define all the necessaries Kubernetes components, as deployments, ingresses, services, etc.

## VSCode and Delve

Once we have our application running into our local Minikube cluster, we want to debug it.
VSCode has a useful debug feature and Delve is a symbolic debugger for GoLang.

>"Symbolic debugging involves directly inspecting the state of a running program, using debugging symbols embedded in the executable to correlate memory locations or stack frames to specific variables or lines of code."

<https://cvw.cac.cornell.edu/Profiling/debugging_runtime_symbolic>

Luckily, we can combine Delve with VSCode quite easily.

## From the beginning (Ubuntu 18.04)

### Roadmap

1. Installing Docker
2. Installing Minikube and kubectl
3. Installing Helm
4. Writing and building our application
5. Generating the Docker image
6. Creating and installing the Helm Chart
    1. Verifying the installation
7. Debugging our application

### 1. Installing Docker

<https://docs.docker.com/engine/install/ubuntu/>

### 2. Installing Minikube and kubectl

kubectl (not required): <https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/>  
Minikube: <https://minikube.sigs.k8s.io/docs/start/>

\*Once Minikube is installed, enable ingress addones.

```bash
minikube addons enable ingress
```

### 3. Installing Helm

<https://helm.sh/docs/intro/install/>

### 4. Writing and building our application

For the purposes of this guide, we are going to run a very simple (and never forgotten) Hello World app.

<https://github.com/josnelihurt/golang-k8s-debug-template/blob/main/cmd/main/main.go>

Create a bin folder where putting the binary

```bash
mkdir bin
```

In order to build our application binary we have to run the following command:

```bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -gcflags=all='-N -l' -o $PRJ_DIR/bin/main $PRJ_DIR/cmd/main/main.go
```

Let's explain some of these params.

* GOOS=linux: the target operating system.
* GOARCH=amd64: the target architecture.
* CGO_ENABLED=0: Cgo is a tool that enables the creation of Go packages that call C code. If cgo is disabled, files that import "C" will not be built by the go tool.
* -gcflags: Used to pass flags to the Go compiler.
  * all: applies to all packages
  * '-N -l': disable optimizations and inlining

>What is inlining? Inlining is the act of combining smaller functions into their respective callers. Is one of a class of fundamental optimizations performed automatically during the compilation process.  
>Why is inlining important?
Inlining is important for two reasons. The first is it removes the overhead of the function call itself. The second is it permits the compiler to more effectively apply other optimization strategies.

### 5. Generating the Docker image

First, write the Dockerfile.

```Dockerfile
# Our base image
FROM golang:1.17.5-alpine AS debugger_srv

RUN (echo 'nameserver 8.8.8.8' >> /etc/resolv.conf || echo "ok") && (apk add --no-cache bash git tzdata build-base ca-certificates && update-ca-certificates || echo "ok")
RUN (echo 'nameserver 8.8.8.8' > /etc/resolv.conf || echo "ok") && (apk add --no-cache bash git tzdata build-base ca-certificates && update-ca-certificates || echo "ok")

# Delve binary installation
RUN go get github.com/go-delve/delve/cmd/dlv

FROM debugger_srv
WORKDIR /app
COPY ./bin/main ./main
RUN chmod 777 ./main
EXPOSE 80 2345

# Start the Delve server
CMD ["dlv", "--listen=:2345", "--headless=true", "--api-version=2", "--accept-multiclient", "--log", "exec", "/app/main"]
```

It is remarkable that we are not running our application directly. **Our main process in this Docker image is the Delve server.** Later, we are going to connect to the Delve server, not to our application, and it is Delve who is running it.

Delve options:

* --listen=2345: Debugging server listen address.
* --headless=true: Run debug server only, in headless mode. Server will accept both JSON-RPC\* or DAP\*\* client connections.
* --api-version=2: Selects JSON-RPC API version when headless.
* --accept-multiclient: Allows a headless server to accept multiple client connections via JSON-RPC or DAP.
* --log: Enable debugging server logging.

\* JSON-RPC <https://en.wikipedia.org/wiki/JSON-RPC>  
\*\* DAP <https://microsoft.github.io/debug-adapter-protocol/>

Let's continue.

Exec the following command to use the internal Minikube Docker Registry to store the built image. So, by installing the Helm Chart into Minikube, the image can be pulled from the internal registry.

```bash
eval $(minikube docker-env)
```

And build the image.

```bash
docker build -t local/golang-k8s-debug -f $PRJ_DIR/Dockerfile $PRJ_DIR
```

### 6. Creating and installing the Helm Chart

Once we have installed Helm in our PC, let's create our Helm Chart.

```bash
mkdir helm && cd helm
helm create golang-k8s-debug
```

<https://helm.sh/docs/helm/helm_create/>

The following folder structure is created as default.

```folder_structure
my-chart
│   .helmignore                # Contains patterns to ignore when packaging Helm charts
│   Chart.yaml                 # Information about your chart    
│   values.yaml                # The default values for your templates
|          
└───charts/                    # Charts that this chart depends on 
│             
└───templates/                 # The template files
    |   _helpers.tpl           # Helper templates and partials
    |   deployment.yaml        # Kubernetes Deployment component definition
    |   hpa.yaml               # Kubernetes Horizontal Pod Autoscaling component definition        
    |   ingress.yaml           # Kubernetes Ingress component definition       
    |   NOTES.txt              # Instructions to chart users
    |   service.yaml           # Kubernetes Service component definition       
    |   serviceaccount.yaml    # Kubernetes Service Account component definition
    └───tests/                 # The test files
```

Let's explore a pair of these files.

Chart.yaml

```yaml
apiVersion: v2
name: golang-k8s-debug
description: A Helm chart for Kubernetes

# A chart can be either an 'application' or a 'library' chart.
#
# Application charts are a collection of templates that can be packaged into versioned archives
# to be deployed.
#
# Library charts provide useful utilities or functions for the chart developer. They're included as
# a dependency of application charts to inject those utilities and functions into the rendering
# pipeline. Library charts do not define any templates and therefore cannot be deployed.
type: application

# This is the chart version. This version number should be incremented each time you make changes
# to the chart and its templates, including the app version.
# Versions are expected to follow Semantic Versioning (https://semver.org/)
version: 0.1.0

# This is the version number of the application being deployed. This version number should be
# incremented each time you make changes to the application. Versions are not expected to
# follow Semantic Versioning. They should reflect the version the application is using.
# It is recommended to use it with quotes.
appVersion: "1.16.0"
```

values.yaml

```yaml
# Default values for golang-k8s-debug.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

replicaCount: 1

image:
  repository: local
  pullPolicy: IfNotPresent
  # Overrides the image tag whose default is the chart appVersion.
  tag: latest

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  # Specifies whether a service account should be created
  create: true
  # Annotations to add to the service account
  annotations: {}
  # The name of the service account to use.
  # If not set and create is true, a name is generated using the fullname template
  name: ""

podAnnotations: {}

podSecurityContext: {}
  # fsGroup: 2000

securityContext: {}
  # capabilities:
  #   drop:
  #   - ALL
  # readOnlyRootFilesystem: true
  # runAsNonRoot: true
  # runAsUser: 1000

service:
  type: ClusterIP
  port: 80
  

ingress:
  enabled: true
  annotations: {}
  kubernetes.io/ingress.class: nginx
  kubernetes.io/tls-acme: "true"
  hosts:
    - host: golang-k8s-debug-srv.local
      path: /
  tls: []
  #  - secretName: chart-example-tls
  #    hosts:
  #      - chart-example.local

resources: {}
  # We usually recommend not to specify default resources and to leave this as a conscious
  # choice for the user. This also increases chances charts run on environments with little
  # resources, such as Minikube. If you do want to specify resources, uncomment the following
  # lines, adjust them as necessary, and remove the curly braces after 'resources:'.
  # limits:
  #   cpu: 100m
  #   memory: 128Mi
  # requests:
  #   cpu: 100m
  #   memory: 128Mi

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
  # targetMemoryUtilizationPercentage: 80

nodeSelector: {}

tolerations: []

affinity: {}
```

It is not strictly necessary to use all the generated definitions from the template folder, because maybe our deployment does not need all of them.

Ok, but... What we are going to create?

*An Ingress.* Manages external access to the services in a cluster, typically HTTP.

Here is important to define in our Values.yaml

```yaml
ingress:
  hosts:
    - host: golang-k8s-debug-srv.local # Corresponds to the entry which points to the Minikube cluster ip in our /etc/host file
      path: /
```

*A Service Account.* Provides an identity for processes that run in a Pod.

*A Service.* Expose an application running on a set of Pods as a network service.

*A Horizontal Pod Autoscaler (hpd).* Automatically updates a workload resource (such as a Deployment), with the aim of automatically scaling the workload to match demand.

*A Deployment.* Provides declarative updates for Pods and ReplicaSets. In this we define the Docker image to be deployed in our Pods.

It is important to define in our Values.yaml

```yaml
image:
  repository: local
  tag: latest
```

\* In our case is important that the Docker image name matches the Helm Chart name, as we are templating the image name to be deployed in our pods.

```yaml
container:
  image:  "{{ .Values.image.repository }}/{{ .Chart.Name }}:{{ .Values.image.tag }}"
```

Ok.

At this point we have created our Helm Chart.

Let's create the namespace for our installation, using *kubectl*.

>In Kubernetes, namespaces provides a mechanism for isolating groups of resources within a single cluster.

**namespace.yaml**

```yaml
---
kind: Namespace
apiVersion: v1
metadata:
  name: local-test
```

```bash
kubectl create -f namespace.yaml
```

Now, it's the truth time. Let's install it in our cluster!

```bash
helm install <our-installation-name> -n <previously-created-namespace> --timeout <time-to-wait-before-marking-the-release-as-successful> <the-chart-to-be-deployed>
```

In our case

```bash
helm install golang-k8s-debug -n local-test --timeout 60m golang-k8s-debug
```

### 6.1 Verifying the installation

Check if the pod is up and running

```bash
kubectl get po -n local-test
```

If the pod has a faulty status, we can check out the logs

```bash
kubectl describe po <pod-name> -n local-test
```

### 7. Debugging our application

Run the following command to forward a local port to the Delve port on the Pod.

```bash
kubectl -n local-test port-forward <pod-name> 2345:2345
```

Add the following configuration to the launch.json, inside .vscode folder at the root of your VSCode workspace.

```json
{
    "name":    "golang-k8s-debug",
    "type":    "go",
    "request": "attach",
    "mode":    "remote",
    "port":    2345,
    "host":    "localhost",
    "cwd":     "${workspaceFolder}/path/to/main.go",
    "trace":   "verbose"
}
```

Start a new Run and Debug console (Ctrl + Shift + D)

Set some breakpoints alongside the flow you want to debug.

Make a request to the microservice endpoint you are debugging. You'll see the program stopped at the breakpoint.

And that's it.

---
