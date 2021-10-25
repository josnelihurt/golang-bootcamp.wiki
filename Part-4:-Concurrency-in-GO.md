Qué es concurrencia, concurrencia vs paralelismo, apoyo 
concurrency in Golang, y porque es bueno Golang la razón historica
goroutines  
mutex
deadlocks
channels in deep
the context
revisar por su parte:
* Patrones, listar

Ejercicio, la db en ram en mapa con multiples creaciones y que tengan que usar un mecanismo diferente a mutex


https://www.youtube.com/watch?v=LSzR0VEraWw

https://changelog.com/gotime/184

https://changelog.com/news/OAOr/visit

Say you want to use this database in an HTTP server that you have running in production, this server is probably serving more than one request at a time. What happens if both requests try to use the DB to write some data into the same section of the map? You'll have a race condition which will cause your http server to panic. Panics are not good, that's why they are called panic. To avoid this you need to guard the operations that are done on the map using whatever Go provides for this. We talked about something that does this in the Fundamentals section.
Once you've implemented that you should write a bit of code that would perform multiple operations on the DB at the same time(look into how the testing.T.Run() method works). Remember to run your tests with the race flag this will allow the go runtime to inspect whether your code has any race conditions.



### Concurrency
#### Goroutines
If you heard of Go then you probably also heard that Go has a kick-ass native support for concurrency. It is extremely simple and very efficient.
For this Go uses the concept of *goroutines*, a goroutine is lightweight thread managed by the Go runtime. This means that in a single OS Thread we can have multiple goroutines, thousands if you want.
This goroutines run in the same address space so you will have to be careful when you are accessing data from multiple goroutines.
This shows a bit how you can use goroutines([GoPlay](https://goplay.space/#cRTTaMlqWj0)):
```golang
package main

import (
	"fmt"
	"time"
)

func importantFeature() {
	fmt.Println("doing important work")
}

func main() {
	importantFeature()

	// you can spawn new goroutines with a simple
	// go funcName
	go importantFeature() // this now created a brand new goroutine

	s := "inside goroutine"
	// you can also spawn goroutines using an
	// anonymous functions
	go func(someString string) {
		fmt.Println("printing from the goroutine")
	}(s)

	for i := 0; i < 5; i++ {
		// we can spawn as many as we like. Try changing
		// i<5 to something like i<1000
		go func(i int) {
			time.Sleep(5 * time.Millisecond)
			fmt.Printf("i=%v\n", i)
		}(i)
	}
	// wait a bit so that we don't exit immediately
	// we need to wait so that at least some of the
	// goroutines get executed. Go doesn't automatically
	// wait for all goroutines, if we don't do synchronization
	// then we will exit and goroutines won't finish executing.
	time.Sleep(25 * time.Millisecond)
}
```

#### Channels
For communicating and synchronizing between different goroutines Go introduced the concept of *channels*. Channels are pipes that connect concurrent goroutines. You can send values from one goroutine and receive them from another. For example([GoPlay](https://goplay.space/#vteRsUOcf1w)):
```golang
package main

import (
	"fmt"
	"time"
)

func main() {
	messages := make(chan string)

	go func() {
		time.Sleep(1 * time.Second)
		// The information flows in the direction of the arrow
		// In this case we are sending data into the messages
		// channel
		messages <- "hi from the goroutine"
	}()

	// now we are receiving the information that is sent to
	// the channel.
	// Note that this will block for a second until the
	// channel has something we can receive.
	m := <-messages
	fmt.Println(m)
}
```
In the comments we specified that the instruction `m := <-messages` will block until the channel has something we can read, so until the goroutine sends something to the messages channel that instruction will block the program there.
Receiving from a channel will *always* block, but sending to the channel may or may not block depending on how we initialize the channel. In the previous example we declared that channel as a synchronous channel, how did we do that? By not specifying a size when we created with `make`(line 9).
If we want to make an asynchronous channel, meaning that it will not block when we try to send something, then we need to declare a **buffered channel**. To create them you have to specify a size when you initialize it with `make`. For example([GoPlay](https://goplay.space/#5V-qhnN3zAs)):
```golang
package main

import (
	"fmt"
	"time"
)

func main() {
	messages := make(chan string, 2)

	// we send two messages that will make
	// the channel full.
	messages <- "hi"
	messages <- "bye"

	// spawn a new goroutine that will read
	// from the channel after three seconds
	go func() {
		time.Sleep(3 * time.Second)
		fmt.Println(<-messages)
	}()

	// if we try to add a message to the channel
	// before one or all of the messages are consumed
	// then the operation will block since there
	// is no more space for that message to fit.
	// So after the previous go routine reads, we
	// will be able to send "hi again"
	messages <- "hi again"

	fmt.Println(<-messages)
	fmt.Println(<-messages)
}
```
We can do something similar to synchronize execution across goroutines. For example, we could use a blocking receive to wait until the goroutine is done executing([GoPlay](https://goplay.space/#-BGwwrmU1ve)):
```golang
package main

import "fmt"
import "time"

// This is the function we'll run in a goroutine. The
// `done` channel will be used to notify another
// goroutine that this function's work is done.
func worker(done chan bool) {
	fmt.Print("working...")
	time.Sleep(time.Second)
	fmt.Println("done")

	// Send a value to notify that we're done.
	done <- true
}

func main() {

	// Start a worker goroutine, giving it the channel to
	// notify on.
	done := make(chan bool, 1)
	go worker(done)

	// Block until we receive a notification from the
	// worker on the channel.
	<-done
}
```
In the previous example we showed that you can send channels as parameters. What you can also do is specify the *direction* of the channel, this will limit the operations we can do. So essentialy we can say "this is a send only channel", "this a receive only channel" or "you can whatever you want, be free". Lets rewrite the previous example, note that inside the worker function we are only sending to the channel, so we can instead do the following:
```golang
func worker(done chan<- bool) {
	fmt.Print("working...")
	time.Sleep(time.Second)
	fmt.Println("done")

	// Send a value to notify that we're done.
	done <- true
}
```
If we wanted to send a receive only channel to a function we could do this:
```golang
// note the direction of the arrow
func someFunc(done <-chan bool) {
	// do work
}
```

Closing a channel indicates that no more values will be sent on it. This can sometimes be useful to indicate a completion to the ones that are receiving from it. Reading from a closed channel does not return error, it returns the zero-value of the type of the channel. So if you have declared a channel of strings and you read from it after closing it you will get all empty strings. If you are using structs then the zero-value will be nil.
This allows us to use the `for range` structure to iterate over the values of the channel until the channel is closed. The next example will cover this use cases([GoPlay](https://goplay.space/#WGVtmD3Ck5C)):
```golang
package main

import (
	"fmt"
	"time"
)

func main() {
	messages := make(chan string, 2)
	done := make(chan bool, 1)

	go func() {
		for {
			// this double assignment allows us to check
			// if the channel was closed or not
			m, ok := <-messages
			if !ok {
				// if ok is false it means that we cannot
				// receive from the channel so it was closed
				fmt.Println("channel closed!")
				// close the channel so that it sends the nil
				// value which will make the last sentence
				// of this program ends and the program exits
				close(done)
				return
			}
			fmt.Printf("received: %v\n", m)
		}
	}()
	// wait before closing the channel
	time.Sleep(2 * time.Second)
	messages <- "hi"
	messages <- "bye"
	close(messages)
	<-done
}
```

Go provides us with a statemente called `select`. This statemente allows a goroutine to wait on multiple communications operations and perform an action whenever we receive something from any of the specified channels. Example([GoPlay](https://goplay.space/#xP74KERfHXl)):
```golang
package main

import "time"
import "fmt"

func main() {
	c1 := make(chan string)
	c2 := make(chan string)

	// Each channel will receive a value after some amount
	// of time, to simulate e.g. blocking RPC operations
	// executing in concurrent goroutines.
	go func() {
		time.Sleep(1 * time.Second)
		c1 <- "one"
	}()
	go func() {
		time.Sleep(2 * time.Second)
		c2 <- "two"
	}()

	// We'll use `select` to await both of these values
	// simultaneously, printing each one as it arrives.
	for i := 0; i < 2; i++ {
		select {
		case msg1 := <-c1:
			fmt.Println("received", msg1)
		case msg2 := <-c2:
			fmt.Println("received", msg2)
		}
	}
}
```
**Exercise:** go to [Go tour binary tree exercise](https://tour.golang.org/concurrency/7) and implement what it's requested

#### Mutexes
You've seen that channels are great for communicating between different goroutines, we can even use it for synchronization. But what if we want to guard a variable so that only one goroutine can access it at the same time. It would be quite cumbersome to implement a solution using only channels. Well, go is nice again and provides us with a library called `sync` that has a bunch of utilities that are useful for doing mutual exclusion using a generally refered to as `mutex`. This example was takend from the GoTour([GoPlay](https://goplay.space/#7L8oJihNE1G)):
```golang
package main

import (
	"fmt"
	"sync"
	"time"
)

// SafeCounter is safe to use concurrently.
type SafeCounter struct {
	v   map[string]int
	mux sync.Mutex
}

// Inc increments the counter for the given key.
func (c *SafeCounter) Inc(key string) {
	c.mux.Lock()
	// Lock so only one goroutine at a time can access the map c.v.
	c.v[key]++
	c.mux.Unlock()
}

// Value returns the current value of the counter for the given key.
func (c *SafeCounter) Value(key string) int {
	c.mux.Lock()
	// Lock so only one goroutine at a time can access the map c.v.
	defer c.mux.Unlock()
	return c.v[key]
}

func main() {
	c := SafeCounter{v: make(map[string]int)}
	for i := 0; i < 1000; i++ {
		go c.Inc("somekey")
	}

	time.Sleep(time.Second)
	fmt.Println(c.Value("somekey"))
}
```
**Exercise:** go to [Go tour web crawler exercise](https://tour.golang.org/concurrency/10) and implement what it's requested.
