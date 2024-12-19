# Quick Overview into the backend

The backend of this app is mainly based in two frameworks:
- Flask ([see more](https://flask.palletsprojects.com/es/stable/))
- SQLAlquemy ([see more](https://docs.sqlalchemy.org/en/20/genindex.html))

This are only the main frameworks used in this proyect, but there are also more libs used for the proyect to work. All of this will be covered in the following sections.

## Starting

The first things you have to know is what is a **backend** of an app. 

The backend of an app refers to the server-side infrastructure and logic that powers the app behind the scenes. It's what allows the app to store, process, retrieve (or get) data, comunicate with external services, and deliver content or responses to the **frontend** (which is the part of the app that the users see and interact with).

The backend is responsible of the handling data, implementing the busines logic, providing an API, authentication and authorization, server-side processing and integration with external services. In short, the backend is the engine of an app, ensuring it can store data, perform operations, and support the user-facing frontend.

There are multiple types of APIs, but in this case, the backend of this app is a `Web API`, that basically is a type of API which is accessed by the [HTTP or HTTPS](https://en.wikipedia.org/wiki/HTTP) protocol.

## What is an API-RESTful?

### API

Let's start with the definition of an [API](https://en.wikipedia.org/wiki/API). An API (Aplication Programming Interface) is a set of definitions, protocols and tools that allow different systems, applications or services communicate each other. In other terms, is like a bridge that makes it easier to switch information between different pieces of software in a structured and controlated way. 

An API acts as a **boundary or interface** that allows two software systems to communicate. It defines the "rules" or "signals" they use to exchange information. It is different from a User Interface because an API is not designed for humans but for machine-to-machine communication. 

Then what is the purpouse of APIs?

**Abstraction is the main purpouse**: APIs expose only the essential parts of a system, hiding unnecessary or complex details.  
Let me explain better with an example: Instead of showing how a system processes a request, the API simply provides a specific action or data. This simplification makes it easier for developers to interact with software. Like what? Well for example the kernel of an OS provide some APIs. One of them are the [System Calls](https://en.wikipedia.org/wiki/System_call#The_library_as_an_intermediary). For example, in Linux based OS, system calls like: `read()`, `write()`, `open()`, or `fork()` are APIs exposed by the kernel. Through these system calls, programs interact with the kernel to perform low-level tasks (e.g., reading files, creating processes, etc.). There are hundreds of system calls in Linux, and they are mostly detailed and described to alow a program invoke them. For example [this](https://man.archlinux.org/man/syscalls.2.en) is a man page that contains documentation about them.

#### More Examples

**Take this analogy: APIs as Building Blocks**: we can compare APIs with **LEGO bricks**, each brick represents a specific piece of software, like a library or service. APIs allow these bricks to "connect" to build something bigger, like joining software components to create a new application. The act of joining pieces through APIs is called **integration**.For example, we look into a weather sensor that offers an API, it demonstrates how it works:
  1. **API Call**: A system sends a specific message (e.g., "What’s the weather now?").  
  2. **API Response**: The sensor sends back the requested data (e.g., "Sunny, 25°C").  
  3. **Integration**: A weather app might combine data from multiple weather sensor APIs to provide comprehensive forecasts.

#### Real-World Value
APIs simplify complex systems by:
  1. Standardizing how systems interact.
  2. Promoting reusability (like using the same building blocks repeatedly).
  3. Supporting modular software design, where small, independent parts work together.

#### How to Think About It:
- **APIs = Communication Tools**: They allow apps, services, or devices to talk to each other without knowing the internal workings of the other party.
- **APIs = Building Blocks**: They let you combine functionality to create more complex systems, like adding a payment gateway to an e-commerce platform or integrating weather data into a travel app.
- **APIs = Contracts**: They define expectations between providers and consumers, making systems reliable and interoperable.

### REST

[**REST (Representational State Transfer)**]() is an architectural style used to design web services and APIs that allows communication between systems over the internet. REST defines a set of principles and constraints for building lightweight, scalable, and easy-to-use APIs.

#### **Core Principles of REST**

1. **Client-Server Architecture**:
   - REST separates the client (frontend) and server (backend) concerns.
   - The client handles the user interface, while the server manages data and business logic.
   - This separation improves scalability and flexibility.

2. **Stateless Communication**:
   - Each API request from the client to the server must contain all the information needed to fulfill the request.
   - The server does not store any client-specific session information. This makes the communication "stateless."
   - For example: If you send a request to retrieve data, the server doesn’t need to remember anything about your previous requests.

3. **Uniform Interface**:
   - REST APIs must follow consistent conventions, which makes them easy to understand and use.
   - This uniformity is often achieved by following HTTP methods and standard status codes:
     - **HTTP Methods**:
       - `GET`: Retrieve data.
       - `POST`: Create a new resource.
       - `PUT`: Update an existing resource.
       - `DELETE`: Remove a resource.
     - **HTTP Status Codes**:
       - `200 OK`: Request was successful.
       - `404 Not Found`: Resource doesn’t exist.
       - `500 Internal Server Error`: Something went wrong on the server.

4. **Resource-Based**:
   - In REST, everything is treated as a **resource**, such as users, products, or files.
   - Resources are identified by **URIs (Uniform Resource Identifiers)**:
     - Example: `https://api.example.com/users/123` refers to the user with ID 123.
   - The API performs actions on these resources using HTTP methods.

5. **Representation of Resources**:
   - Resources are represented in a format that clients can understand, such as:
     - JSON (most common).
     - XML.
     - HTML or plain text in some cases.
   - Example: A response to `GET /users/123` might return:
     ```json
     {
       "id": 123,
       "name": "John Doe",
       "email": "johndoe@example.com"
     }
     ```

6. **Statelessness Promotes Scalability**:
   - Since REST doesn’t rely on server-side sessions, servers can handle more requests without keeping track of client-specific state. This improves scalability.

7. **Caching**:
   - REST APIs support caching mechanisms to improve performance and reduce server load.
   - Example: Using HTTP headers like `Cache-Control` or `ETag` to let the client cache responses for later use.

8. **Layered System**:
   - REST allows an architecture where components (e.g., servers, load balancers, proxies) are layered. The client doesn’t need to know if it's directly interacting with the origin server or an intermediary.

---

### **Key Advantages of REST**
- **Simple and Lightweight**: REST works directly over HTTP, requiring no additional protocols.
- **Scalable**: Statelessness and caching make it easy to scale RESTful APIs.
- **Flexible and Language-Agnostic**: Any programming language can consume a RESTful API.
- **Widely Supported**: REST is the most common standard for web APIs, making it compatible with many tools and systems.

---

### **REST in Action (Example)**

#### Scenario: Retrieving user information from a REST API
1. **Request**:
   - A client sends an HTTP request to a server to retrieve data about a user with ID `123`.
   ```http
   GET /users/123 HTTP/1.1
   Host: api.example.com
   ```

2. **Response**:
   - The server responds with the requested resource in JSON format:
   ```http
   HTTP/1.1 200 OK
   Content-Type: application/json
   ```
   ```json
   {
     "id": 123,
     "name": "Alice",
     "email": "alice@example.com"
   }
   ```

#### Scenario: Creating a new user
1. **Request**:
   ```http
   POST /users HTTP/1.1
   Host: api.example.com
   Content-Type: application/json
   ```
   ```json
   {
     "name": "Bob",
     "email": "bob@example.com"
   }
   ```

2. **Response**:
   ```http
   HTTP/1.1 201 Created
   Content-Type: application/json
   Location: /users/456
   ```
   ```json
   {
     "id": 456,
     "name": "Bob",
     "email": "bob@example.com"
   }
   ```

---

### **REST vs Other API Architectures**
- REST is different from other styles, such as **SOAP** (which is more rigid and uses XML) or **GraphQL** (which gives clients more control over the structure of the response).

---

### **Conclusion**
REST is all about providing a structured and consistent way for systems to interact. By leveraging HTTP and resources, RESTful APIs make communication simpler, scalable, and easier to use for developers. If you'd like, I can show how to build a simple REST API in a programming language of your choice!

## Flask introduction

Flask is a lightweight WSGI web application framework. It is designed to make getting started quick and easy, with the ability to scale up to complex applications.

> You may say: "Yeah, a WSGI. What in the earth is that thing? 

Well, let me explain you. The Web Server Gateway Interface (WSGI) is a simple [calling convention](https://en.wikipedia.org/wiki/Calling_convention) for [web servers](https://en.wikipedia.org/wiki/Web_server) to forward requests to [web applications](https://en.wikipedia.org/wiki/Web_application) or [frameworks](https://en.wikipedia.org/wiki/Web_framework) written in the [Python programming language](https://en.wikipedia.org/wiki/Python_(programming_language)). It's basically a python standard that defines how a web server and applications communicate with each other.

Now we know what is a WSGI, lets continue with Flask. 

In flask an app may look like this:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

So what did that code do?

1. First we imported the [Flask](https://flask.palletsprojects.com/en/stable/api/#flask.Flask) class. An instance of this class will be our WSGI application.
2. Next we create an instance of this class. The first argument is the name of the application’s module or package. `__name__` is a convenient shortcut for this that is appropriate for most cases. This is needed so that Flask knows where to look for resources such as templates and static files. 
3. We then use the [route()](https://flask.palletsprojects.com/en/stable/api/#flask.Flask.route) decorator to tell Flask what URL should trigger our function.
4. The function returns the message we want to display in the user’s browser. The default content type is HTML, so HTML in the string will be rendered by the browser.

Save it as `app.py` or something you like. Avoid `flask.py` because it would conflict with flask itself.

Then to execute it there are multiple ways:
1. Using `flask` cli command:
```bash
# If you name it app, flask automatically detect it and run it
flask run
# Other way to run is
flask --app `app-name` run
```
2. Using python:
```bash
python3 app.py
```
See [Command Line Interface](https://flask.palletsprojects.com/en/stable/cli/) for more details.

After watching this, lets see what is going on in this proyect.

## Flask in this proyect

In this proyect, if you navigate throught the backend directory, you will see an `app.py` file. As you may guess, this file contains the rules to start the backend app. So, lets take a look inside it.

```python
from main import create_app
import os

app = create_app()

app.app_context().push()

from main import db

if __name__ == '__main__':
    db.create_all()
    app.run(debug=True,port=os.getenv('PORT'))
```

As you can see, even though it looks very similar, there is some unfamiliar syntax. Lets look deeper to see what's going on.

First as you can see, we import `create_app()` method from module `main` (as it's stored in `__init__.py` file, when `main` module is called, the imports and elements are initialized) and the `os` lib. Then we call `create_app()` method. Lets look whats inside of this method:

Well to see the method is better to take a look into the entire `__init__.py` file stored in the main module.

```python
from flask import Flask
from dotenv import load_dotenv
from flask_restful import Api
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from flask_jwt_extended import JWTManager
from flask_mail import Mail
import os

api = Api()
db = SQLAlchemy()
migrate = Migrate()
jwt = JWTManager()
mailsender = Mail()

def create_app():
    app=Flask(__name__)
    load_dotenv()

    if not os.path.exists(os.getenv("DATABASE_PATH")+os.getenv("DATABASE_NAME")):
        os.mknod(os.getenv("DATABASE_PATH")+os.getenv("DATABASE_NAME"))

    app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
    app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:////'+os.getenv('DATABASE_PATH')+os.getenv('DATABASE_NAME')
    db.init_app(app)
    migrate.init_app(app,db)

    import main.resources as resources

    #User
    api.add_resource(resources.UsersResources, '/users')
    api.add_resource(resources.UserResources, '/user/<id>')
    #Book
    api.add_resource(resources.BooksResources, '/books')
    api.add_resource(resources.BookResources, '/book/<id>')
    #Rent
    api.add_resource(resources.RentsResources, '/rents')
    api.add_resource(resources.RentResources, '/rent/<id>')
    #Notifications
    api.add_resource(resources.NotificationsResources, '/notifications')
    api.add_resource(resources.NotificationResources, '/notification/<id>')
    #Comments
    api.add_resource(resources.CommentsResources, '/comments')
    api.add_resource(resources.CommentResources, '/comment/<id>')
    #Authors
    api.add_resource(resources.AuthorsResources, '/authors')
    api.add_resource(resources.AuthorResources, '/author/<id>')
    #BookCopy
    api.add_resource(resources.BookCopiesResources, '/copies')
    api.add_resource(resources.BookCopyResources, '/copy/<id>')

    api.init_app(app)

    app.config['JWT_SECRET_KEY'] = os.getenv('JWT_SECRET_KEY')
    app.config['JWT_ACCESS_TOKEN_EXPIRES'] = int(os.getenv('JWT_ACCESS_TOKEN_EXPIRES'))
    jwt.init_app(app)

    from main.auth import routes
    app.register_blueprint(routes.auth)
    
    app.config['MAIL_HOSTNAME'] = os.getenv('MAIL_HOSTNAME')
    app.config['MAIL_SERVER'] = os.getenv('MAIL_SERVER')
    app.config['MAIL_PORT'] = os.getenv('MAIL_PORT')
    app.config['MAIL_USE_TLS'] = os.getenv('MAIL_USE_TLS')
    app.config['MAIL_USERNAME'] = os.getenv('MAIL_USERNAME')
    app.config['MAIL_PASSWORD'] = os.getenv('MAIL_PASSWORD')
    app.config['FLASKY_MAIL_SENDER'] = os.getenv('FLASKY_MAIL_SENDER')
    mailsender.init_app(app)

    return app
```

Yea, now is clear, isn't it? Well, out of jokes, lets look what's going on. The first lines are mostly imports, but first we will focus in the line 1.

The first line of the file import Flask, and that's what we were suposed to do when creating a flask app. So in this file, we are creating a flask app. If we jump right into line 16 , where the `create_app` method is declared