<div align="center">

# 💬 Real-Time Chat Application

A full-stack real-time chat application built with Go, React, TypeScript, and WebSockets. Features instant messaging, friend management, and user presence tracking.

[![Go](https://img.shields.io/badge/Go-1.23-00ADD8?style=flat&logo=go&logoColor=white)](https://golang.org/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=flat&logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Demo](#-demo)

</div>

---

## 📋 Overview

This is a modern real-time chat application that enables users to communicate instantly with their friends. Built with a Go backend using WebSockets for real-time communication and a React + TypeScript frontend with Redux for state management.

## ✨ Features

- **Real-Time Messaging** - Instant message delivery using WebSockets
- **Friend Management** - Add, remove, and search for friends
- **Friend Requests** - Send and accept friend requests
- **Block Users** - Block and unblock users as needed
- **User Authentication** - Secure login and registration with session management
- **Message History** - Persistent storage of all conversations
- **User Presence** - See when users are online
- **Responsive Design** - Works seamlessly on desktop and mobile devices

## 🛠️ Tech Stack

### Backend
- **Go 1.23** - High-performance backend server
- **Gorilla WebSocket** - Real-time bidirectional communication
- **MySQL** - Relational database for data persistence
- **Gorilla Sessions** - Secure session management
- **CORS** - Cross-origin resource sharing support

### Frontend
- **React 19** - Modern UI framework
- **TypeScript 5.7** - Type-safe JavaScript
- **Redux Toolkit** - State management
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client
- **React Router** - Client-side routing

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- [Go 1.23+](https://golang.org/dl/)
- [Node.js 18+](https://nodejs.org/)
- [MySQL 8.0+](https://www.mysql.com/downloads/) or XAMPP

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/shaeelhashmi/Chat-application.git
   cd Chat-application
   ```

2. **Set up the database**

   Create a new database in MySQL:
   ```sql
   CREATE DATABASE auth;
   USE auth;
   ```

   Execute the following SQL commands to create the required tables:

   <details>
   <summary>Click to expand SQL schema</summary>

   ```sql
   CREATE TABLE `users` (
     `id` int(255) NOT NULL AUTO_INCREMENT,
     `username` varchar(15) DEFAULT NULL,
     `password` varchar(255) DEFAULT NULL,
     `salt` blob DEFAULT NULL,
     `fullName` varchar(255) DEFAULT NULL,
     PRIMARY KEY (`id`),
     UNIQUE KEY `username` (`username`)
   );

   CREATE TABLE `sessions` (
     `username` varchar(15) NOT NULL,
     `sessionID` varchar(255) NOT NULL,
     `EndDate` datetime DEFAULT (current_timestamp() + interval 1 hour),
     PRIMARY KEY (`username`)
   );

   CREATE TABLE `friends` (
     `id` int(255) NOT NULL AUTO_INCREMENT,
     `Friend1` int(255) DEFAULT NULL,
     `Friend2` int(255) DEFAULT NULL,
     `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
     PRIMARY KEY (`id`),
     KEY `Friend1` (`Friend1`),
     KEY `Friend2` (`Friend2`),
     CONSTRAINT `friends_ibfk_1` FOREIGN KEY (`Friend1`) REFERENCES `users` (`id`) ON DELETE CASCADE,
     CONSTRAINT `friends_ibfk_2` FOREIGN KEY (`Friend2`) REFERENCES `users` (`id`) ON DELETE CASCADE
   );

   CREATE TABLE `requests` (
     `id` int(11) NOT NULL AUTO_INCREMENT,
     `sender` int(255) DEFAULT NULL,
     `receiver` int(255) DEFAULT NULL,
     `status` enum('Pending','Accepted') DEFAULT 'Pending',
     `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
     PRIMARY KEY (`id`),
     KEY `sender` (`sender`),
     KEY `receiver` (`receiver`),
     CONSTRAINT `requests_ibfk_1` FOREIGN KEY (`sender`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
     CONSTRAINT `requests_ibfk_2` FOREIGN KEY (`receiver`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
   );

   CREATE TABLE `messages` (
     `id` int(11) NOT NULL AUTO_INCREMENT,
     `sender` int(255) DEFAULT NULL,
     `receiver` int(255) DEFAULT NULL,
     `message` text DEFAULT NULL,
     `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
     PRIMARY KEY (`id`),
     KEY `sender` (`sender`),
     KEY `receiver` (`receiver`),
     CONSTRAINT `messages_ibfk_1` FOREIGN KEY (`sender`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
     CONSTRAINT `messages_ibfk_2` FOREIGN KEY (`receiver`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
   );

   CREATE TABLE `events` (
     `id` int(255) NOT NULL AUTO_INCREMENT,
     `Evnt` varchar(255) DEFAULT NULL,
     `createdAt` timestamp NOT NULL DEFAULT current_timestamp(),
     `relatedTo` int(255) DEFAULT NULL,
     PRIMARY KEY (`id`),
     KEY `events_ibfk_1` (`relatedTo`),
     CONSTRAINT `events_ibfk_1` FOREIGN KEY (`relatedTo`) REFERENCES `users` (`id`) ON DELETE CASCADE
   );

   CREATE TABLE `blocked_users` (
     `id` int(11) NOT NULL AUTO_INCREMENT,
     `blocked_by` int(11) DEFAULT NULL,
     `blocked` int(11) DEFAULT NULL,
     `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
     PRIMARY KEY (`id`),
     KEY `blocked` (`blocked`),
     KEY `blocked_users_ibfk_1` (`blocked_by`),
     CONSTRAINT `blocked_users_ibfk_1` FOREIGN KEY (`blocked_by`) REFERENCES `users` (`id`) ON DELETE CASCADE,
     CONSTRAINT `blocked_users_ibfk_2` FOREIGN KEY (`blocked`) REFERENCES `users` (`id`)
   );
   ```
   </details>

3. **Configure the backend**

   Navigate to the backend directory and create a `.env` file:
   ```bash
   cd backend
   ```

   Create a `.env` file with the following variables:
   ```env
   DBUSER=your_database_username
   DBPASS=your_database_password
   Address=http://localhost:8080
   SESSION_KEY=your_random_secret_key_here
   ```

4. **Start the backend server**
   ```bash
   go run main.go
   ```

   The backend server will start on `http://localhost:8080`

5. **Set up the frontend**

   Open a new terminal and navigate to the frontend directory:
   ```bash
   cd chat-app-frontend
   npm install
   ```

6. **Start the frontend development server**
   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:5173`

## 📺 Demo

Watch a video demonstration of the application in action:

[![Watch Demo](https://img.shields.io/badge/▶️%20Watch%20Demo-YouTube-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/watch?v=6v7y6cmazsw)

## 📁 Project Structure

```
Chat-application/
├── backend/              # Go backend server
│   ├── APIS/            # REST API handlers
│   ├── Auth/            # Authentication logic
│   ├── Socket/          # WebSocket implementation
│   ├── Friends/         # Friend management
│   ├── Messages/        # Message handling
│   ├── Block/           # User blocking functionality
│   └── main.go          # Application entry point
│
└── chat-app-frontend/   # React frontend
    ├── src/             # Source files
    ├── public/          # Static assets
    └── package.json     # Frontend dependencies
```

## 🔐 Security Features

- Password hashing with salts
- Secure session management
- SQL injection prevention using prepared statements
- CORS configuration for API security
- Input validation and sanitization

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is available for educational and personal use.

## 👤 Author

**Shaeel Hashmi**

- Portfolio: [shaeelhashmi.github.io](https://shaeelhashmi.github.io/)
- LinkedIn: [Muhammad Shaeel Arshad Hashmi](https://www.linkedin.com/in/muhammad-shaeel-arshad-hashmi/)
- GitHub: [@shaeelhashmi](https://github.com/shaeelhashmi)

---

<div align="center">

Made with ❤️ by Shaeel Hashmi

If you found this project helpful, please consider giving it a ⭐!

</div>
