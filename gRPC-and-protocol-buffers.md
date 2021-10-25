## What is gRPC?
gRPC (gRPC Remote Procedure Calls) is an open-source remote procedure call (RPC) system. gRPC protocol was designed by Google it can be transported using TCP or HTTP/2. Protocol Buffers is the interface description language and provides features such as authentication, bidirectional streaming, and flow control, blocking or nonblocking bindings, and cancellation and timeouts. From protocol buffer, you can generate code that will act as client/server in many programming [languages](https://grpc.io/docs/languages/). One of the common use cases for protocol buffer is transporting communication between microservices. All this is given it transport the data as binary data in contrast to RESFull/HTTP application that transports its data using text. Take a moment to view this [benchmark comparison](https://medium.com/sahibinden-technology/benchmarking-rest-vs-grpc-5d4b34360911)


![grpc-image](https://grpc.io/img/landing-2.svg)

## Protocol buffers definitions 
Protocol buffer is a technology for serializing data, all this is made from a contract where you define the structured data. The contract file has the extension `.proto`, which uses a syntaxis described on [this](https://developers.google.com/protocol-buffers/docs/overview) link. The basic two elements of the protocol buffer definitions are `messages` and `services`. The names are quite expressive, isn't, here it is an example of a `message`


```go
message Car {
  int32 id = 1;
  string brand = 2;
  string model = 3;
  int32 year = 4;
  bool in_production = 5;
}
```

The keyword `message` identifies a struct of data, in this example, it represents a Car struct with the fields listed inside the brackets. You may have noticed the `=` sign and a number after every field, haven't you?. This is because gRPC protocol is binary, so the fields must be identified to be serialized and de-serialized, this means if you open the message to be transported it is not text, it is just a bunch of zeros and ones. Please consider expanding your knowledge through the [documentation](https://developers.google.com/protocol-buffers/docs/overview). After you have defined the data to transport you will need to define the services that you will expose or consume. Take a look at the following example:

```go
// The car service definition.
service CarStock {
  rpc GetCars (GetCarsRequest) returns (GetCarsResponse) {}
}

// The request message
message GetCarsRequest {
  string brand = 1;
}

// The response message
message GetCarsResponse {
  repeated Car message = 1;
}

message Car {
  int32 id = 1;
  string brand = 2;
  string model = 3;
  int32 year = 4;
  bool in_production = 5;
}

```

It is quite common that you create a `message` a tuple of request-response messages for every `rpc` method. Inside every request-response, you add the message that you have previously defined. The only keyword that you may be wondering what is it is `repeated`, repeated represents a slice or array on the final programming language. 

## Example walkthrough of working with gRPC 
Since repeating the same examples of creating a simple 
[justforfunc #31: gRPC Basics](https://www.youtube.com/watch?v=uolTUtioIrc)

## Resources

[Introduction to gRPC](https://www.youtube.com/watch?v=hNFM2pDGwKI)
[Building high-performance microservices with Kubernetes, Go, and gRPC (Google Cloud Next '17)](https://www.youtube.com/watch?v=YiNt4kUnnIM)
[podcast](https://changelog.com/gotime/61)

