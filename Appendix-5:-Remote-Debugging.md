# Remote Debugging

Remote debugging using VSCode.

## Problem it pretends to solve

Sometimes happens it is really hard to debug an error when we work with a lot of integrated microservices and when most of them run into a remote and difficult-to-reach kubernetes cluster.

What if we had an easy way to getup all of this environment into an accessible cluster?

## Kubernetes and Minikube

As we know, Kubernetes  
>"is a portable, extensible, open-source platform for managing containerized workloads and services" 
>
<https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/>  
<https://blog.risingstack.com/the-history-of-kubernetes/>

But is not an option (my personal opinion) to take the trouble to manually create and configure the entire Kubernetes ecosystem, which is full of its own microservices, its own networking rules, and all of this has to work like a Swiss watch.

### Minikube, thanks for being there

Fortunately, in July 2016 the k8s team released Minikube, a tool that makes it easy to run Kubernetes locally.

<https://minikube.sigs.k8s.io/docs/>

## Docker and Helm

Docker is the most popular engine for containerizing applications. Even though it provides a platform for deploying and managing running applications, we are going to use the Docker client, which is the primary way to interact with the Docker daemon (dockerd), for our application image creation.
This image will contain all the environment needed for our application to run into a container. while a container is a runnable instance of an image.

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

## From the beginning

### Roadmap

1. Installing Docker
2. Installing Minikube
3. Installing Helm
4. Writing our application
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

    mkdir bin

In order to build our application binary we have to run the following command:

    GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -gcflags=all='-N -l' -o $PRJ_DIR/bin/main $PRJ_DIR/cmd/main/main.go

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


