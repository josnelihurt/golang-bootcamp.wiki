## Gin Gonic

[Gin](https://github.com/gin-gonic/gin) for short, is a web framework written in Golang. It allows development of APIs that focuses on performance, simplicity and customization. It can be used to build web applications and microservices.

This is an open-source project that uses a custom version of [HttpRouter](https://github.com/julienschmidt/httprouter), which means it can navigate through your API routes faster than most frameworks out there. The creators also claim it can run 40 times faster than [Martini](https://github.com/go-martini/martini), a relatively similar framework to Gin.

Gin doesn’t come with a ton of fancy features out of the box. It only gives you the essential tools to build an API, such as routing, form validation, etc. So for tasks such as authenticating users, uploading files, and sending emails, you need to either install another third-party library or implement them yourself.

### Example

```go
package main

import "github.com/gin-gonic/gin"

func main() {
	r := gin.Default()
	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{
			"message": "pong",
		})
	})
	r.Run() // listen and serve on localhost:8080
}
```

### Aditional resources

* [Tutorial:Microservice and web application using Gin](https://semaphoreci.com/community/tutorials/building-go-web-applications-and-microservices-using-gin)