## What is go kit?

Go kit is a collection of Go (golang) packages (libraries) that help you build robust, reliable, maintainable microservices. It was originally conceived as a toolkit to help larger (so-called modern enterprise) organizations adopt Go as an implementation language. 
But it very quickly “grew downward”, and now serves smaller startups and organizations just as well. 

***

## The go kit concept

go kit is based on the clean architecture concept by Robert C. Martin (Uncle Bob) wich is described in deep [here](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

![go kit based on clean architecture](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

***

## Design — How is a Go kit microservice modeled?

We see that Go kit microservices are modeled like an onion, with many layers. The layers can be grouped into our three domains:

1. The innermost service domain is where all of the business logic is implemented. 
2. The middle endpoint domain is where each method of your service is abstracted to the generic endpoint. 
3. The transport domain is where endpoints are bound to concrete transports like HTTP or gRPC.

You implement the core business logic by defining an interface for your service and providing a concrete implementation. Then, you write service middlewares to provide additional functionality, like logging, analytics, instrumentation — anything that needs knowledge of your business domain.

In short, Go kit tries to enforce strict separation of concerns through studious use of the middleware (or decorator) pattern.

A go kit microservice might be imagined like this 

![go kit how it looks](https://gokit.io/faq/onion.png)

***

## A look into each go kit domain

### Transport

The transport domain is bound to concrete transports like HTTP or gRPC. Can support a legacy HTTP API and a newer RPC service, all in a single microservice.

![transport domain image](https://res.cloudinary.com/practicaldev/image/fetch/s--AUa8bzwQ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://eltonminetto.dev/images/posts/gokit_transport.png)

### Endpoint

An endpoint an action/handler on a controller; If you implement two transports (HTTP and gRPC), you might have two methods of sending requests to the same endpoint.

![endpoint domain image](https://res.cloudinary.com/practicaldev/image/fetch/s--Qj3R_t8U--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://eltonminetto.dev/images/posts/gokit_endpoint.png)

### Service

Services are where all of the business logic is implemented. In Go kit, services are typically modeled as interfaces, and implementations of those interfaces contain the business logic. That is, the business logic should have no knowledge of endpoint- or especially transport-domain concepts: your service shouldn’t know anything about HTTP headers, or gRPC error codes.

![service domain image](https://res.cloudinary.com/practicaldev/image/fetch/s--hF6R90KD--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://eltonminetto.dev/images/posts/gokit_service.png)


***


## Middlewares

Go kit tries to enforce a strict separation of concerns through use of the middleware (or decorator) pattern. 

Here are some Go kit packages:

* Authentication: Basic, casbin, JWT.
* Circuit Breaker: Hystrix, GoBreaker, and HandyBreaker.
* Logging: Provide an interface for structured logging. Recognizes that logs are data. They need context and semantics to be useful for analysis. Supported formats are logfmt and JSON.
* Metrics: Provides uniform interfaces for service instrumentation. Comes with counters, gauges, and histograms. Has adapters for CloudWatch, Prometheus, Graphite, DogStatsD, StatsD, expvar, and more.
* Rate Limit: Uses Go's token bucket implementation.
* Service Discovery: Consul, DNS SRV, etcd, Eureka, ZooKeeper, and more.
* Tracing: OpenCensus, OpenTracing, and Zipkin.
* Transport: AMQP, AWS Lambda, gRPC, HTTP, NATS, Thrift.

***

## go kit drawbacks

### Too verbose

When using the go-kit, it was very noticeable that the overhead of adding API you your service is very high. You need to add a lot of code, which is mostly copy-paste of other APIs and there are too many places to make mistakes.
To add a single simple API, you should add:
a. Function in the interface (make sense) b. Implementation (make sense) c. Endpoint factory function d. Transport function e. Request encoder, request decoder, response encoder and response decoder. f. Add the endpoint to the server g. Add the endpoint to the client.

### Hard to understand

The main reason for this verbosity is the layer separation for the business logic, endpoint and transport, which is nice, and benefits in nice abstractions for the client-side load balancing, circuit breaking, tracing, etc. But it is hard to understand.

### The interface{} API

When using the go-kit, your endpoints get an interface{} object and return an interface{}, error tuple. You need to explicitly write the conversion to your implementation function. Actually, your endpoint factory will almost be a copy-paste of the following function:

```go
 	func makeUppercaseEndpoint(svc StringService) endpoint.Endpoint {
	  return func(ctx context.Context, request interface{}) (interface{}, error) {
		req := request.(myRequest)
		v, err := svc.Function(req.A, req.B)
		if err != nil {
		  return myResponse{v, err.Error()}, nil
		}
		return myResponse{v, ""}, nil
	  }
	}
```


## Resources

https://golang.org/

https://gokit.io/faq/

https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html







