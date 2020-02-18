## REST
REpresentational State Transfer. Originally presented by Roy Fielding in 2000. It is an architectural style for distributed hypermedia systems.

## The Principles of REST

1. Client-Server: Separating the user interface concerns from the data storage concerns allows for improved portability across multiple platforms and improved scalability achieved by simplifying server components. 

2. Stateless - The individual requests from client to server are required to contain all of the information necessary to make a valid request. The client cannot use any stored context on the server to form the request. This results in the session state being stored entirely on the client side.

3. Cacheable - The response of a request must be explicitly labeled as to whether its contents are cacheable or non-cacheable. If the response is cacheable, then the client can cache the response and reuse its data for future equivalent requests.

4. Uniform interface - REST is defined by 4 interface constraints.
  - Identification of resources
  - Manipulation of resources through representations
  - Self-descriptive messages
  - Hypermedia as the engine of the application state

5. Layered system - Allows an architecture to be made up of hierarchical layers, so that each component cannot "see" beyond the immediate layer with which they are interacting.

6. Code on demand (optional) - Allows client functionality to be extended by downloading and executing code in the form of scripts or applets. This has the result of simplifying clients by reducing how many features need to be pre-implimented.