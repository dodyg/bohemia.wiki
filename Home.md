Welcome to the bohemia wiki!

The NDC protocol is big. This wiki will add explanation and notes for part of the protocols that are related to the aggregation.

[[Airline Profile| Airline Profile]]

We will concentrate on the discovery and the delivery of the AirshoppingRq/Rs part of the equation.

This aggregator will store and maintain a list of [[Airline Profiles| Airline Profile]] which give direction on what kind of requests (affinity or attribute based) each Airline will respond to.

The nature of NDC means that

- An OTA (Online Travel Agent) can query multiple aggregator at the same time.
- An aggregator can pass the query to multiple aggregator at the back end and relay the results back

  

Sandbox

- https://github.com/nderkach/ba-ndc-examples