## Request Body - String and Numeric Validation in FastAPI

In this lesson, we will cover how to handle and validate request bodies in FastAPI using Pydantic. We’ll introduce POST requests and demonstrate how to use Pydantic models for data validation. 

### What is a POST Request?

A POST request is an HTTP method used to send data to a server to create or update a resource. Unlike GET requests, which retrieve data, POST requests include data in the body of the request. This is ideal for operations like submitting form data, uploading files, or creating new records in a database.

### Example Use Case

Consider an API for managing an inventory where users can add new items with a name, price, and description. A POST request is used to send this information to the server to create a new item.

## Handling JSON Data with Pydantic

Pydantic is a library for data validation and settings management using Python type annotations. It allows you to define data models and automatically validates and parses request data.

### Setting Up FastAPI with Pydantic

Create a file named main.py and define your FastAPI application along with Pydantic models:

```
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from typing import Optional

app = FastAPI()

# In-memory store for items
items_db = {}

# Define Pydantic model for item data
class Item(BaseModel):
    name: str = Field(..., example="Item Name")
    price: float = Field(..., gt=0, example=10.0)  # Must be greater than 0
    description: Optional[str] = Field(None, example="This is an item.")
```

### Why Use Pydantic?

* Automatic Validation: Pydantic models automatically validate incoming data. If data doesn’t meet the defined criteria (e.g., a required field is missing or a value is out of range), FastAPI returns an error before the data reaches your business logic.
* Type Safety: Pydantic enforces type annotations, ensuring that each field in the model has the correct data type. For example, a field defined as a float will not accept a string, preventing many common bugs.
* Data Parsing: Pydantic can automatically parse and convert incoming data into the correct types. This is particularly useful when working with JSON data, where types might not always match Python’s expectations.
* Integration with FastAPI: FastAPI tightly integrates with Pydantic, allowing you to define request and response models in a way that is both concise and powerful. This makes your code cleaner and easier to maintain.

### Creating and Validating Items with POST

Define a POST endpoint to create new items using the Item model for validation:

```
@app.post("/items/", status_code=201)
def create_item(item: Item):
    # Generate a new item_id
    item_id = len(items_db) + 1
    items_db[item_id] = item.dict()

    return {"item_id": item_id, "item": items_db[item_id]}
```

### Retrieving Items with GET

Now, let's add a GET endpoint to retrieve the list of items. This will allow us to verify that the POST request worked

```
@app.get("/items/{item_id}")
def read_item(item_id: int):
    item = items_db.get(item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"item_id": item_id, "item": item}
```

### Explanation
* POST Request (/items/): Receives data, validates it using the Pydantic model, and stores it in the items_db dictionary.
* GET Request (/items/{item_id}): Retrieves the item by item_id from the items_db. If the item doesn't exist, it returns a 404 error.

## Testing the Endpoints

Testing ensures that your API works correctly. You can use several tools to test POST and GET requests:

## Testing with Curl

Test the POST request:

```
curl -X POST "http://127.0.0.1:8000/items/" \
-H "Content-Type: application/json" \
-d '{"name": "Item 1", "price": 10.0, "description": "This is item 1"}'
```

Then, test the GET request to retrieve the item by its ID:

```
curl -X GET "http://127.0.0.1:8000/items/1"
```

## Testing with Postman

#### POST Request:
Set the request type to POST.
Enter the URL: http://127.0.0.1:8000/items/.
Go to the Body tab, select raw, and choose JSON from the dropdown.
Enter your JSON data and click Send.

#### GET Request:

Set the request type to GET.
Enter the URL: http://127.0.0.1:8000/items/1.
Click Send to retrieve the item.

