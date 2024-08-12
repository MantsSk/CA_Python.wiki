## What is FastAPI?
FastAPI is a modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints. It's designed to be easy to use and fast to implement, while also providing high performance.

## Key Features of FastAPI:

**Speed**: FastAPI is one of the fastest Python web frameworks. It’s built on Starlette for the web parts and Pydantic for the data parts.

**Ease of Use**: Designed to be easy to use and intuitive, with a minimal learning curve.

**Data Validation**: Automatic data validation based on Python type annotations.

**Documentation**: Automatically generates interactive API documentation with Swagger UI and ReDoc.

**Asynchronous Support**: Built-in support for Python’s async and await syntax.

## Setting Up Your Environment
Before starting with FastAPI, you need to have Python installed. FastAPI also requires an ASGI server to run, such as uvicorn.

**Step 1: Install Python**
Ensure Python 3.7 or higher is installed on your system. You can download it from [python.org](https://www.python.org/downloads/).

**Step 2: Install FastAPI and Uvicorn**
You can install FastAPI and Uvicorn using pip:

```
pip install fastapi uvicorn
```

## Your First FastAPI Application
Let's create a simple "Hello World" API using FastAPI.

**Step 1: Create the main application file**
Create a file named main.py:

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}
```

**Step 2: Run the FastAPI Application**
You can run the application using Uvicorn:

```
uvicorn main:app --reload
```

**main**: The name of the Python file.
**app**: The FastAPI instance created in the file.
**--reload**: Automatically reloads the server when you make changes to the code.

When you run this command, you’ll see something like this:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [28720] using statreload
INFO:     Started server process [28722]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

Open your browser (or other tools if you prefer something else - Python requests, Postman, Insomnia) and navigate to http://127.0.0.1:8000/. You should see a JSON response:
```
{
  "message": "Hello World"
}
```

**Step 3: Explore Automatic Documentation**

FastAPI automatically generates interactive documentation for your API.

**Swagger UI**: Go to http://127.0.0.1:8000/docs
<img width="1531" alt="image" src="https://github.com/user-attachments/assets/55880747-bd26-45aa-93f6-178e8be2c62d">


**ReDoc**: Go to http://127.0.0.1:8000/redoc

<img width="1728" alt="image" src="https://github.com/user-attachments/assets/1e5850eb-f9f0-4ed6-8292-650489cf0219">


These interfaces allow you to interact with your API directly from the browser.



