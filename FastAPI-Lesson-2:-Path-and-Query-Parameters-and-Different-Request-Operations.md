## Path Parameters
Path parameters are used to capture specific parts of the URL and pass them as arguments to your API endpoints. For example, if you have an API that needs to retrieve a user by their ID, you can use a path parameter to capture that ID.

### Example: Using Path Parameters
Let's extend the main.py from the previous lesson.

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}

@app.get("/users/{user_id}")
def read_user(user_id: int):
    return {"user_id": user_id}

```

**In this example:**

user_id is a path parameter that is captured from the URL and passed to the read_user function.
The function then returns the user_id in a JSON response.

**How to use it:**

Start the FastAPI application with uvicorn main:app --reload.
Navigate to http://127.0.0.1:8000/users/42 

You should see the following JSON response:

```
{
  "user_id": 42
}
```

#### Testing with Curl
To test the path parameter with curl, run the following command in your terminal:

```
curl -X GET "http://127.0.0.1:8000/users/42"
```

This curl command sends a GET request to your FastAPI server, using the specified path parameter (42). The expected output will be:

```
{
  "user_id": 42
}
```

## Query Parameters

Query parameters are optional parameters that are added to the URL after the ? symbol. They are often used to filter, sort, or paginate data.

**Example: Using Query Parameters**
Let's modify the previous example to include a query parameter:

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}

@app.get("/users/{user_id}")
def read_user(user_id: int, q: str = None):
    if q:
        return {"user_id": user_id, "query": q}
    return {"user_id": user_id}
```

**In this example:**
q is an optional query parameter. If it is provided, it is included in the response; otherwise, it is ignored.

**How to use it:**
Start the FastAPI application with uvicorn main:app --reload.
Navigate to http://127.0.0.1:8000/users/42?q=fastapi.

You should see the following JSON response:

```
{
  "user_id": 42,
  "query": "fastapi"
}
```

If you navigate to http://127.0.0.1:8000/users/42 without the query parameter, the response will be:

```
{
  "user_id": 42
}
```

#### Testing with Curl
To test the query parameter with curl, run the following command:

```
curl -X GET "http://127.0.0.1:8000/users/42?q=fastapi"
```

The expected output will be:

```
{
  "user_id": 42,
  "query": "fastapi"
}
```

To test without the query parameter:

```
curl -X GET "http://127.0.0.1:8000/users/42"
```

The output will be:

```
{
  "user_id": 42
}
```

## Combining Path and Query Parameters

Path and query parameters can be combined to create more dynamic and complex endpoints.

**Example: Combining Path and Query Parameters**

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None, short: bool = False):
    item = {"item_id": item_id}
    if q:
        item.update({"query": q})
    if short:
        item.update({"description": "This is a short description."})
    else:
        item.update({"description": "This is a long description with more details."})
    return item
```

In this example:

* item_id is a required path parameter.
* q is an optional query parameter.
* short is another query parameter that defaults to False.


**How to use it:**

Start the FastAPI application with uvicorn main:app --reload.
Navigate to http://127.0.0.1:8000/items/10?q=fastapi&short=True

You should see the following JSON response:

```
{
  "item_id": 10,
  "query": "fastapi",
  "description": "This is a short description."
}
```

## Operations

FastAPI makes it easy to create APIs that support various HTTP methods like GET, PUT, POST, and DELETE. In this introduction, we'll explore these HTTP methods and provide examples of how to use them. HTTP Methods in FastAPI:

FastAPI leverages Python type hints to define routes and their respective HTTP methods, making it a breeze to work with HTTP verbs. Here's an overview of each of these methods:

**GET** - Used for retrieving data from the server.
**POST** - Used for creating new data on the server.
**PUT** - Used for updating existing data on the server.
**DELETE** - Used for deleting data on the server.

## Examples of Using HTTP Methods in FastAPI:

### GET Method:
The GET method is used to retrieve data. In FastAPI, you can define a route that handles GET requests as follows:

```
from fastapi import FastAPI
app = FastAPI()

# Define a GET route
@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

#### Testing with Curl
To test a GET method with curl, run:

```
curl -X GET "http://127.0.0.1:8000/items/1"
```

Expected output:

```
{
  "item_id": 1
}
```

In this example, when you make a GET request to /items/{item_id}, it returns a JSON response with the item_id parameter.

### POST Method:
The POST method is used to create new data. Here's an example of handling POST requests:

```
from fastapi import FastAPI
app = FastAPI()

# Define a POST route
@app.post("/items/")
def create_item(item: dict):
    # In a real application, you would typically save the item to a database.
    return item
```

In this example, when you make a POST request to /items/ with a JSON payload, it returns the same data you sent in the request.

### Testing with Curl
To test a POST method with curl, run:

```
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"name": "item1", "price": 20}'
```

You will get:
```
{
  "name": "item1",
  "price": 20
}
```

### PUT Method:
The PUT method is used to update existing data. Here's an example:

```
from fastapi import FastAPI
app = FastAPI()

# Define a PUT route
@app.put("/items/{item_id}")
def update_item(item_id: int, updated_item: dict):
    # In a real application, you would typically update the item with the given item_id in a database.
    return {"item_id": item_id, "updated_item": updated_item}
```
When you make a PUT request to /items/{item_id} with a JSON payload, it updates the item associated with the specified item_id.

#### Testing with Curl
To test a PUT method with curl, run:

```
curl -X PUT "http://127.0.0.1:8000/items/1" -H "Content-Type: application/json" -d '{"name": "new_item", "price": 30}'
```

```
{
  "item_id": 1,
  "updated_item": {
    "name": "new_item",
    "price": 30
  }
}
```

### DELETE Method:
The DELETE method is used to delete data. Here's an example:

```
from fastapi import FastAPI, HTTPException
app = FastAPI()

# Define a DELETE route
@app.delete("/items/{item_id}")
def delete_item(item_id: int):
    # In a real application, you would typically delete the item with the given item_id from a database.
    return {"message": f"Item {item_id} has been deleted"}
```

A DELETE request to /items/{item_id} deletes the item associated with the specified item_id.

#### Testing with Curl
To test a DELETE method with curl, run:

```
curl -X DELETE "http://127.0.0.1:8000/items/1"
```
Expected output

```
{
  "message": "Item 1 has been deleted"
}
```

In these examples, we've shown how to use FastAPI to handle common HTTP methods. FastAPI's automatic request and response handling, as well as its built-in data validation and documentation generation, make it a powerful tool for building web APIs that are not only easy to develop but also well-documented and efficient.

## Exercises:

**Sample Data**

We'll use the following sample dictionary for books:

```
books = {
    1: {"title": "The Great Gatsby", "author": "F. Scott Fitzgerald", "year": 1925},
    2: {"title": "To Kill a Mockingbird", "author": "Harper Lee", "year": 1960},
    3: {"title": "1984", "author": "George Orwell", "year": 1949}
}
```
For user profiles, use this sample dictionary:

```
users = {
    1: {"name": "Alice", "age": 30, "email": "alice@example.com"},
    2: {"name": "Bob", "age": 25, "email": "bob@example.com"},
    3: {"name": "Charlie", "age": 35, "email": "charlie@example.com"}
}
```

### Exercise 1: Using Path Parameters

Create a FastAPI endpoint that returns the details of a book using the book ID as a path parameter. Implement an endpoint /books/{book_id} that retrieves and returns the book information from the books dictionary using the provided book_id.

Testing: Use the following curl command to test your endpoint:

```
curl -X GET "http://127.0.0.1:8000/books/1"
```

Expected output:

```
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925
}
```
### Exercise 2: Combining Path and Query Parameters
Task: Create an endpoint that returns details of an order using both path and query parameters (e.g., /orders/{order_id}?status=shipped).

Implement an endpoint /orders/{order_id} that takes an order_id as a path parameter and an optional status query parameter. If status is provided, include it in the response.

For example:
```
curl -X GET "http://127.0.0.1:8000/orders/1?status=shipped"
```

Expected Output:

```
{
  "order_id": 1,
  "status": "shipped"
}
```

### Exercise 3: Testing Different HTTP Methods
Task: Implement endpoints for all HTTP methods (GET, POST, PUT, DELETE) for managing user profiles.


**GET**: Implement /users/{user_id} to retrieve a user profile using the users dictionary.

**POST**: Implement /users/ to add a new user profile.

**PUT**: Implement /users/{user_id} to update an existing user profile.

**DELETE**: Implement /users/{user_id} to delete a user profile.

For now, you can delete data from dictionary we provided.
