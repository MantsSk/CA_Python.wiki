In this chapter, we will explore how to handle more complex request data using body parameters in FastAPI. We'll learn how to define and validate request bodies, use fields for validation, and work with nested models for more structured data. This will allow you to build more robust and feature-rich APIs.

## Understanding Body Parameters

When building APIs, it's common to accept data sent in the body of a request, especially with POST, PUT, or PATCH methods. FastAPI uses Pydantic models to define and validate these body parameters.

### Example: Accepting a Simple Request Body

Let's start by creating a POST endpoint that accepts a simple JSON object representing a user's profile.

```
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UserProfile(BaseModel):
    name: str
    age: int
    email: str

@app.post("/user/")
def create_user(profile: UserProfile):
    return {"message": f"User {profile.name} created successfully!"}
```

**Explanation:**

* Pydantic Model: We define a UserProfile model that includes name, age, and email. This model will automatically validate the incoming data.
* POST Endpoint: The /user/ endpoint accepts a UserProfile object from the request body and returns a success message.

### Testing the Endpoint:

**Using curl:**

```
curl -X POST "http://127.0.0.1:8000/user/" -H "Content-Type: application/json" -d '{"name": "Alice", "age": 30, "email": "alice@example.com"}'
```
```
{
    "message": "User Alice created successfully!"
}
```

## Using Fields for Validation

FastAPI allows you to add more sophisticated validation rules to your models by using Pydantic's Field class.

```
from pydantic import BaseModel, Field

class UserProfile(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)
    age: int = Field(..., gt=0, le=120)
    email: str = Field(..., regex=r'^\S+@\S+\.\S+$')

@app.post("/user/")
def create_user(profile: UserProfile):
    return {"message": f"User {profile.name} created successfully!"}
```

**Explanation:**

* min_length and max_length: Ensures the name field is between 2 and 50 characters.
* gt and le: Ensures the age is a positive integer and less than or equal to 120.
* regex: Ensures the email field matches a valid email pattern.

**Testing the Endpoint:**

Request with valid data like below will result in same result: 

```
curl -X POST "http://127.0.0.1:8000/user/" -H "Content-Type: application/json" -d '{"name": "A", "age": 150, "email": "invalid-email"}'
```

```
{"message":"User Alice created successfully!"}%
```

However, if you input invalid data like this:

```
curl -X POST "http://127.0.0.1:8000/user/" -H "Content-Type: application/json" -d '{"name": "A", "age": 150, "email": "invalid-email"}'
```

You will see output outlining errors:

```
{
    "detail": [
        {
            "loc": ["body", "name"],
            "msg": "ensure this value has at least 2 characters",
            "type": "value_error"
        },
        {
            "loc": ["body", "age"],
            "msg": "ensure this value is less than or equal to 120",
            "type": "value_error"
        },
        {
            "loc": ["body", "email"],
            "msg": "string does not match pattern '^\\S+@\\S+\\.\\S+$'",
            "type": "value_error"
        }
    ]
}
```

## Working with Nested Models

In many cases, you'll need to handle more complex data structures, such as a user profile that includes an address or other nested objects. FastAPI supports nested models for this purpose.

```
from pydantic import BaseModel

class Address(BaseModel):
    street: str
    city: str
    zipcode: str

class UserProfile(BaseModel):
    name: str
    age: int
    email: str
    address: Address

@app.post("/user/")
def create_user(profile: UserProfile):
    return {"message": f"User {profile.name} from {profile.address.city} created successfully!"}
```

**Explanation:**

* Nested Model: We created an Address model that is nested inside the UserProfile model.
* Using Nested Data: The POST endpoint can now access nested data, like profile.address.city.

You can test out the API using similar call as before:

```
curl -X POST "http://127.0.0.1:8000/user/" -H "Content-Type: application/json" -d '{"name": "Alice", "age": 30, "email": "alice@example.com", "address": {"street": "123 Main St", "city": "Wonderland", "zipcode": "12345"}}'
```

## Exercises

### Exercise 1: Create a Product Endpoint

Objective:
Create a POST endpoint that accepts a product's details.

Task:
Create a Product model with the following fields: name, price, and quantity.
Add validation: name should be between 3 and 100 characters, price should be a positive float, and quantity should be a positive integer.
Create a POST endpoint /product/ that accepts a Product model and returns a success message.

### Exercise 2: User with Contact Information

Create a POST endpoint to accept user data including additional contact information.

Task:
Define a Contact model with phone_number and alternate_email.
Update the User model to include this new Contact model.
Implement a POST endpoint /user/ that accepts the updated User model and returns a success message.


### Exercise 3: Product with Category:

Create a more complex model involving a nested category for the product.

Task:
Define a Category model with category_name and description.
Update the Product model to include this new Category model.
Implement a POST endpoint /product/ that accepts the updated Product model and returns a success message.
