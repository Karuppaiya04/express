# Node.js & Express Tutorial Project

A comprehensive tutorial project demonstrating Node.js and Express.js fundamentals with a practical user management API.

## 🚀 Features

- **Express Server** - Complete web server setup
- **RESTful API** - Full CRUD operations
- **Static File Serving** - HTML, CSS, and other assets
- **JSON Middleware** - Handle JSON requests and responses
- **Error Handling** - Proper 404 and error responses
- **Interactive Frontend** - Test API directly from the browser

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)

## 🛠️ Installation

1. Install dependencies:

```bash
npm install
```

2. Start the server:

```bash
npm start
```

3. For development with auto-reload:

```bash
npm run dev
```

4. Open your browser and navigate to:

```
http://localhost:3000
```

## 📁 Project Structure

```
express-tutorial/
├── web_server.js      # Main Express server with API routes
├── package.json       # Project configuration and dependencies
├── index.html         # Home page with API demo
├── about.html         # About page
├── public/            # Static files directory
│   └── styles.css     # Stylesheet
└── README.md          # This file
```

## 🔌 API Endpoints

### Users API

| Method | Endpoint         | Description     |
| ------ | ---------------- | --------------- |
| GET    | `/api/users`     | Get all users   |
| GET    | `/api/users/:id` | Get user by ID  |
| POST   | `/api/users`     | Create new user |
| PUT    | `/api/users/:id` | Update user     |
| DELETE | `/api/users/:id` | Delete user     |

### Example Requests

**Get all users:**

```bash
curl http://localhost:3000/api/users
```

**Create a new user:**

```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice Johnson","email":"alice@example.com"}'
```

**Update a user:**

```bash
curl -X PUT http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Updated","email":"john.new@example.com"}'
```

**Delete a user:**

```bash
curl -X DELETE http://localhost:3000/api/users/1
```

## 🎓 Learning Objectives

This tutorial covers:

1. **Setting up an Express server**

   - Installing Express
   - Creating a basic server
   - Configuring ports

2. **Routing**

   - Creating GET routes
   - Creating POST routes
   - Route parameters
   - Query parameters

3. **Middleware**

   - Using `express.json()`
   - Using `express.urlencoded()`
   - Serving static files

4. **RESTful API Design**

   - CRUD operations
   - HTTP methods (GET, POST, PUT, DELETE)
   - Status codes
   - JSON responses

5. **Error Handling**
   - 404 Not Found
   - 500 Server Errors
   - Validation errors

## 🔧 Technologies Used

- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **HTML5** - Frontend structure
- **CSS3** - Styling
- **JavaScript (ES6+)** - Client-side logic

## 📚 Next Steps

After completing this tutorial, you can explore:

- Database integration (MongoDB, PostgreSQL)
- Authentication & Authorization (JWT, Passport.js)
- Template engines (EJS, Pug)
- Testing (Jest, Mocha)
- Deployment (Heroku, AWS, DigitalOcean)

## 🤝 Contributing

Feel free to fork this project and make improvements!

## 📝 License

ISC

## 👨‍💻 Author

Created as a learning resource for Node.js and Express beginners.

---

Happy coding! 🎉
