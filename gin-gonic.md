## Gin Gonic

[Gin](https://github.com/gin-gonic/gin) for short, is a web framework written in Golang. It allows development of APIs that focuses on performance, simplicity and customization.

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