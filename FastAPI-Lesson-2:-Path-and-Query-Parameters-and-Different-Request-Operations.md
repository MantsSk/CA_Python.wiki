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

In these examples, we've shown how to use FastAPI to handle common HTTP methods. FastAPI's automatic request and response handling, as well as its built-in data validation and documentation generation, make it a powerful tool for building web APIs that are not only easy to develop but also well-documented and efficient.

## Exercises:
### Task Nr.1 : 
Create a simple API client which by default greets you and returns current time in YYYY:MM:DD h:m:s

### Task Nr.2: 
Create a simple CLI program that has 3 options to choose from:

**a :** Generate a random word

**b:** Get current time in different part of the world (you can choose NYC, Paris, Honk Kong etc.)

**c:** create a very secured password (https://www.bu.edu/tech/support/information-security/security-for-everyone/how-to-choose-a-strong-password/)

For every option there should be a the separate endpoint to serve this data.


