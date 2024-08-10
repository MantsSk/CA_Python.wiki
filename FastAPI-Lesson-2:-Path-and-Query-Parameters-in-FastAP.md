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

## Homework
* Create an endpoint that accepts a path parameter for a product_id and an optional query parameter detail to return more information about the product.
* Experiment with different combinations of path and query parameters to see how they interact.

## Additional Resources
* Path Parameters - FastAPI Documentation
* Query Parameters - FastAPI Documentation