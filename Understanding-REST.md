**REST** is an architectural style for designing distributed systems.REST is not strictly related to HTTP, but it is most commonly associated with it.

**Principles of REST**

**Resources** expose easily understood directory structure URIs.

**Representations** transfer JSON or XML to represent data objects and attributes.

**Messages** use HTTP methods explicitly (for example, GET, POST, PUT, and DELETE).

**Stateless** interactions store no client context on the server between requests. State dependencies limit and restrict scalability. The client holds session state.

                             **Using HTTP Methods for RESTful Services**

***

Use HTTP methods to map CRUD (create, retrieve, update, delete) operations to HTTP requests.

## 1. **GET - Read**

The HTTP GET method is used to **read** (or retrieve) a representation of a resource. 

**Syntax :** GET /addresses/1

**Entire Collection (e.g. /customers) :** 200 (OK), list of customers. Use pagination, sorting and filtering to navigate big lists.

**Specific Item (e.g. /customers/{id}) :** 200 (OK), single customer.404 (Not Found), if ID not found or invalid.

2. **# **POST - Create**

The POST verb is most-often utilized to **create** new resources.

**Syntax :** POST /addresses

**Entire Collection (e.g. /customers) :** 201 (Created), 'Location' header with link to /customers/{id} containing new ID.

**Specific Item (e.g. /customers/{id}) :** 404 (Not Found), 409 (Conflict) if resource already exists..

3. # **PUT - Update/Replace**

PUT is most-often utilized for **update** capabilities, PUT-ing to a known resource URI with the request body containing the newly-updated representation of the original resource.

**Syntax:** PUT /addresses/1 (Modify the address with an ID of 1:)

**Entire Collection (e.g. /customers) :** 405 (Method Not Allowed), unless you want to update/replace every resource in the entire collection.

**Specific Item (e.g. /customers/{id}) :** 200 (OK) or 204 (No Content). 404 (Not Found), if ID not found or invalid.

