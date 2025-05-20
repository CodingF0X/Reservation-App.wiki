# Residence Reservation Distributed System

A Domain-Driven Design Approach to developing reservations system 

***

## Summary 
**Draftr **is a straightforward, distributed system for managing residence reservations. While similar in concept to platforms like Airbnb, Draftr simplifies the underlying complexity. This project primarily serves to demonstrate a synchronous microservice architectural style incorporating key patterns such as service discovery, circuit breakers, and event-driven design.

The system is composed of four distinct services live in a monorepo:

Auth: Handles all aspects of user authentication and authorization.
Reservations: Stores and manages all reservation-related details.
Payments: Processes payments securely via Stripe.
Notifications: Informs clients of reservation status using Nodemailer.js.
When a user initiates a reservation, the request is sent to the Payments service via TCP message to process the transaction with Stripe. If the payment is successful, the Payments service sends the response back to the reservation service via the same channel, which in turn the latter emits a TCP event to the Notifications service, which then sends a confirmation email to the client.