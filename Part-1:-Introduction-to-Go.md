# Installation

On this first part, we will get a Golang environment up and running, so let's get ready to start coding amazing stuffs :sunglasses:

To achieve that, we will face two ways to get and install Go in our Linux system (Yep, we use Linux 'cause it is amazing to work on that). 

- The first approximation consists of just download the zipped Golang binary, and then, extract it on the `/usr/local` folder 
- The second way relies upon the installation using a script. This script allows us to have multiple versions of Golang and switching between them without any pain in the middle. At the time this bootcamp was written the Golang's version is `1.17.2`

### Approximation 1:
* Download the zipped Golang files from [official](https://golang.org/doc/install) website:
```
wget https://golang.org/dl/go1.17.2.linux-amd64.tar.gz
```

* Then, extract the file you downloaded into `/usr/local`, creating a Go tree in `/usr/local/go`
```
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.17.2.linux-amd64.tar.gz
```

* Add the Go's binary to the `PATH`
```
export PATH=$PATH:/usr/local/go/bin
```

* Reload the PATH just typing `bash` or `zsh` depends on the shell that you are using

* Finally, ensure that Go is up and running
```
go version
```
that should be print something like:
```
go version go1.15.15 linux/amd64
```

_NOTE: that installation tutorial was extracted from the official Golang page_
[https://golang.org/doc/install](https://golang.org/doc/install)



### Approximation 2:
in that case we will use `gvm` or `go version manager`, plase follow the next installation guide: [https://github.com/moovweb/gvm](https://github.com/moovweb/gvm)

# Environment setup

Continuing with the bootstrapping for our working environment, let's install `vcode` and then, install some helpful extensions for development with Go

## Installing vscode
download the deb package for vscode from: [https://code.visualstudio.com/docs/?dv=linux64_deb](https://code.visualstudio.com/docs/?dv=linux64_deb)

then, install it
```
sudo dpkg -i code_1.61.0-1633631387_amd64.deb
```
_NOTE: the name of the deb package can be different that the example is showing_

once you have already vscode installed, execute it just type in your terminal `vscode . ` that command will launch visual studio code GUI.

## Installing plugins

Once having vscode up and running, please go to the extensions tab and install the next list of recommendable plugins:
 - Go [source](https://marketplace.visualstudio.com/items?itemName=golang.Go)
 - Code Spell checker [source](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
-----------
Instación go  (Sebas)
IDE
Configuración
- Plugins 
Hello World GO !!!
Comandos para compilar, build, link donde está explicado documentación 

Objetivos tener un binario compilado


#### Project 1: My first Go program
[project description]
Screenshot, qué se requiere? 