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

## 2. **POST - Create**

The POST verb is most-often utilized to **create** new resources.

**Syntax :** POST /addresses

**Entire Collection (e.g. /customers) :** 201 (Created), 'Location' header with link to /customers/{id} containing new ID.

**Specific Item (e.g. /customers/{id}) :** 404 (Not Found), 409 (Conflict) if resource already exists..

## 3.**PUT - Update/Replace**

PUT is most-often utilized for **update** capabilities, PUT-ing to a known resource URI with the request body containing the newly-updated representation of the original resource.

**Syntax:** PUT /addresses/1 (Modify the address with an ID of 1:)

**Entire Collection (e.g. /customers) :** 405 (Method Not Allowed), unless you want to update/replace every resource in the entire collection.

**Specific Item (e.g. /customers/{id}) :** 200 (OK) or 204 (No Content). 404 (Not Found), if ID not found or invalid.

**Note:** PUT replaces an existing entity. If only a subset of data elements are provided, the rest will be replaced with empty or null.

## **4. PATCH - Update/Modify**

PATCH is used for **modify** capabilities. The PATCH request only needs to contain the changes to the resource, not the complete resource.

**Syntax:** PATCH /addresses/1

**Entire Collection (e.g. /customers) :** 405 (Method Not Allowed), unless you want to modify the collection itself.

**Specific Item (e.g. /customers/{id}) :** 200 (OK) or 204 (No Content). 404 (Not Found), if ID not found or invalid.

**Note :** Difference Between Put and Patch 

**put **

if i want to change myfirst name then send put request for Update

**{ "first": "Nazmul", "last": "hasan" } **

but here has one problem is put request that when i want to send put request i have to send all two parameters that is first and last so it is mandatory to send all value again

**patch :**

patch request says . only send the data which one you want to update and it won't effecting or changing other data .
so no need to send all value again . just i want to update my first name so i need to send only first name to update .

## **5. DELETE - Delete**

DELETE is pretty easy to understand. It is used to **delete** a resource identified by a URI.

**Syntax:** DELETE /addresses/1

**Entire Collection (e.g. /customers) :** 405 (Method Not Allowed), unless you want to delete the whole collection—not often desirable.

**Specific Item (e.g. /customers/{id}) :** 200 (OK). 404 (Not Found), if ID not found or invalid.

