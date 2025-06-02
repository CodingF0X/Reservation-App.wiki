# Goals
As mentioned earlier, the primary goal of this project is proof of concept, so the project has its pitfalls and limitations. Amongst those limitations: 

<br/> 

1. A user can retrieve all reservations and properties listed regardless of if they belong to that user or not.
2. Payments and Notifactions microservices do not store any data into any storage.
3. Both Payments and Notifications services as too small to be in a microservice, however, i built them to prove the concept of MSA and TCP.
4. Since the overall architecture relies on **Synchronous** inter-services calls, hey become tightly linked in a chain i would depict it as follows: <br/>
Reservations Microservice => Property-Catalog Microservice => Payments Microservice => Notifications Microservice <br/> 

(Assuming the user is already logged in.) In this chain, priorities flow from left (highest) to right (lowest). If any service—especially one earlier in the sequence—goes down, it interrupts the entire booking process. <br/>

one solution to this is to utilize a **message broker** (i.e, Kafka or RabbitMQ). This approach will transform the design to a **Asynchronous Architectural Pattern** which decouples the services and increases resilience in the system. <br/> 
Another improvement i would consider is, I pass the responsibility to the API-Gateway to emit events and send TCP messages to the target microservice. This will also make each service unwary of one another, which will increase the level of decoupling between each service.
