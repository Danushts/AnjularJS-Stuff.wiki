**REST** is an architectural style for designing distributed systems.REST is not strictly related to HTTP, but it is most commonly associated with it.

**Principles of REST**

**Resources** expose easily understood directory structure URIs.

**Representations** transfer JSON or XML to represent data objects and attributes.

**Messages** use HTTP methods explicitly (for example, GET, POST, PUT, and DELETE).

**Stateless** interactions store no client context on the server between requests. State dependencies limit and restrict scalability. The client holds session state.

                             **Using HTTP Methods for RESTful Services**

***

Use HTTP methods to map CRUD (create, retrieve, update, delete) operations to HTTP requests.

1. **GET**

The HTTP GET method is used to **read** (or retrieve) a representation of a resource. 

           **Syntax :** > GET /addresses/1
           **Entire Collection (e.g. /customers) :** 200 (OK), list of customers. 
                   Use pagination, sorting and filtering to navigate big lists.
           **Specific Item (e.g. /customers/{id}) :** 200 (OK), single customer. 
                   404 (Not Found), if ID not found or invalid.


