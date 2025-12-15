
# EventEase – Event Booking & Management Platform

EventEase is a full-stack web application that streamlines the process of discovering, booking, and managing events. It provides a secure and user-friendly platform where users can explore events, authenticate themselves, make bookings, and receive notifications. The backend exposes RESTful APIs built with Node.js and Express, while MongoDB ensures reliable data persistence.

---

## 🚀 Key Highlights

* Secure user authentication and authorization
* Event listing, exploration, and booking system
* Backend APIs designed following REST principles
* Database-driven architecture using MongoDB
* Email notifications for important user actions
* Environment-based configuration for security and scalability

---

## ✨ Core Features

### 🔐 User Management

* User registration and login
* Password encryption using bcrypt
* JWT-based authentication for protected routes

### 📅 Event Handling

* Browse available events
* Book events securely
* Store booking details in the database

### 💳 Payments (Planned / Integrated)

* Event booking endpoint designed for payment gateway integration

### 📧 Notifications

* Email notifications using Nodemailer (e.g., booking confirmation)

---

## 🛠️ Tech Stack

### Backend

* **Node.js** – JavaScript runtime
* **Express.js** – Web framework
* **MongoDB** – NoSQL database
* **Mongoose** – MongoDB ODM
* **JWT (JSON Web Tokens)** – Authentication
* **bcrypt** – Password hashing
* **dotenv** – Environment variable management
* **CORS** – Cross-Origin Resource Sharing
* **Nodemailer** – Email services

### Frontend

* HTML
* CSS
* JavaScript

---


## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/sriharsha0x1/Event-Ease
cd EventEase
```

### 2️⃣ Install Dependencies

```bash
npm install
cd backend
npm install
```

### 3️⃣ Environment Configuration

Create a `.env` file inside the **backend** folder and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
# Add email service credentials if required
```

---

## ▶️ Running the Application

### Development Mode

```bash
npm run dev
```

> Requires **nodemon**

### Production Mode

```bash
npm start
```

The backend server will start on:

```
http://localhost:5000
```

---

## 🌐 Accessing the Frontend

* Open the main HTML file (e.g., `proj.html`) in a browser
* Or configure the backend to serve static frontend files

---

## 🔮 Future Enhancements

* Full payment gateway integration
* Admin dashboard for event management
* Role-based access control
* Enhanced UI with modern frontend frameworks
* Deployment to cloud platforms

---

## 📌 Conclusion

EventEase is a scalable and modular event management solution designed with security and usability in mind. It serves as a strong foundation for building a real-world event booking platform and can be extended with additional features as needed.

---

⭐ *Feel free to fork, modify, and enhance the project!*
