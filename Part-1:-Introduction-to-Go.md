## Installation

In this first part, we will get a Golang environment up and running, so let's get ready to start coding amazing stuff :sunglasses:

To achieve that, we will face two ways to get and install Go in our Linux system (Yep, we use Linux 'cause it is amazing to work on that). 

- The first approximation consists of just download the zipped Golang binary, and then, extract it on the `/usr/local` folder 
- The second way relies upon the installation using a script. This script allows us to have multiple versions of Golang and switching between them without any pain in the middle. At the time this bootcamp was written the Golang's version is `1.17.2`

### Approximation 1:
* Download the zipped Golang files from [official](https://golang.org/doc/install) website:
```sh
wget https://golang.org/dl/go1.17.2.linux-amd64.tar.gz
```

* Then, extract the file you downloaded into `/usr/local`, creating a Golang tree in `/usr/local/go`
```sh
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.17.2.linux-amd64.tar.gz
```

* Add the Golang's binary to the `PATH`, so you can execute it anywhere:
```sh
export PATH=$PATH:/usr/local/go/bin
```

* Reload the `PATH` just typing `bash` or `zsh` depending on the shell that you are using.

* Finally, ensure that Golang is up and running:
```sh
go version
```

That should print something like this:
```sh
go version go1.17.2 linux/amd64
```

_NOTE: this installation tutorial was extracted from the official Golang [website](https://golang.org/doc/install)_

### Approximation 2:
The second approach uses `gvm` or `go version manager`, please follow the next installation [guide](https://github.com/moovweb/gvm).

## Environment setup
To continue with the bootstrapping for our working environment, let's install `vscode` and then, install some helpful extensions to develop with Golang.

### Installing vscode
Download the deb package for `vscode` from [the official website](https://code.visualstudio.com/docs/?dv=linux64_deb). Then, install it:
```sh
sudo dpkg -i code_1.61.0-1633631387_amd64.deb
```

_NOTE: the name of the deb package can be different from the example._

Once you have already `vscode` installed, execute it just typing `vscode` in your terminal. This command launches the IDE.
![](https://github.com/josnelihurt/golang-bootcamp/blob/main/docs/images/Introduction_to_Go/basic_vscode.png)

## Installing plugins

Once having `vscode` up and running, please go to the extensions tab and install the next list of recommendable plugins:
* Go [source](https://marketplace.visualstudio.com/items?itemName=golang.Go)
* Code Spell checker [source](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
* Gitlens...

![Installed extensions](https://github.com/josnelihurt/golang-bootcamp/blob/main/docs/images/Introduction_to_Go/vscode_extensions.png)

## I'ts time to hello world in Golang

Let's create a new file called `hw.go` and write the next code:
```go
package main

import "fmt"

func main() {
	fmt.Println("Hello world!")
}
```

In golang, we have some options to build and run our code. The first one consist on use `go run` that basically builds an run the code without generating a binary file.

```
go run hw.go
```
It would show you the `hello world` print
```sh
$ go run hw.go 
Hello world!
```

The second approach consist on generate and run an executable binary.
```sh
go build hw.go
./main
```

For more information about to build and compile Golang files, please check the [official documentation](https://golang.org/doc/tutorial/compile-install)

## Challenge
create a Golang program that receives a string via program parameter and print the reverse of that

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