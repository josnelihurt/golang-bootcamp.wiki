The final challenge is to create several pieces of the same project to get confident with all the main concepts in golang and gRPC. 

We'll be building different parts of the same project, all they communicating to provide a single functionality.

On the first hand, we have a REST API in charge of making some public methods to expose. In the diagram at the end of this page, you can check what they are. So you will use "go kit" to build it and gRPC to communicate with the other pieces of our service; you can find the "User" entity in the diagram too; this will be our main entity throughout all the project services.
The next step y to implement and gRPC service that allows communicating with a Mysql Repository this service allocates her methods this service provides us the information by querying into de Mysql Database,  you can check at the diagram those specific methods(functions).

For a long Story short, at this moment we have a REST API to expose some information and interact with our gRPC service, helping us bring the user information from our  MySql repository.

But why not use a new implementation of our DB, then ¿why only relational DB?, we can use too a NoSQL DB  let's go and implement a MongoDB in this project too, as, in the UserService, we'll create and gRPC service called UserDetailService, the main idea is tho implement the same methods and queries but adding some additional function in this and querying from the Mongo Database. 

Wait, what if in a specific moment, we want to choose between one or the other? let's improve our service, we can use just an ENV(environment) variable to choose which of the services the REST API will be using.

Not the end yet, to correctly and ensure that our services will work doesn0t matter the server, we have to containerize each part of this project ( Rest API, gRPC services, and Databases) with docker. 

Finally, please write the documentation about all de development and al configs as much as possible, ( endpoints, how make s were set up the docker containers)





![img](https://raw.githubusercontent.com/josnelihurt/golang-bootcamp/main/docs/dia/final_project.svg)