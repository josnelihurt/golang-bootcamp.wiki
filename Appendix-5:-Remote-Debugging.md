# Remote Debugging

Remote debugging using VSCode.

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

\* kubectl is the CLI to communicate and interact with our local Minikube cluster.

<https://minikube.sigs.k8s.io/docs/>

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
7. Debugging our application

### 1. Installing Docker

<https://docs.docker.com/engine/install/ubuntu/>

### 2. Installing Minikube and kubectl

kubectl (not required): <https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/>  
Minikube: <https://minikube.sigs.k8s.io/docs/start/>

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
docker build -t local/my-deployment-name -f $PRJ_DIR/Dockerfile $PRJ_DIR
```

### 6. Creating and installing the Helm Chart

Once we have installed Helm on our PC, let's create our Helm Chart.

```bash
mkdir helm && cd helm
helm create my-chart
```

The following folder structure has been created

```folder_structure
my-chart
│   .helmignore   # Contains patterns to ignore when packaging Helm charts.
│   Chart.yaml    # Information about your chart    
│   values.yaml   # The default values for your templates
|
└───charts/       # Charts that this chart depends on 
│   
└───templates/    # The template files
    │   tests/    # The test files
```
