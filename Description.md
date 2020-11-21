This demo demonstrates how to use `RabbitMQ` with `SocketIO`.
There are four parts:
* Client
* Server
* Queue manager- `RabbitMQ`
* Workers
![Architecture](https://raw.githubusercontent.com/ronikar/RabbitMQ-SocketIO-Demo/master/wiki/architecture.jpg)

## Execute the task
* The client sends a message to the server
* The server recieves from the client the message, creates task and sends it to the queue manager.
* The worker gets the tasks and eventually executes the task

## Return the result to the client
* The worker executes the task and returns the result to the server (by using exclusive queue for the specific server)
* The server pushes the result to the appropriate client
