
# Java Full-Stack E-Commerce Application

A full-stack multi-vendor e-commerce application built using **React, Spring Boot, and MySQL**, designed to provide a seamless online shopping experience with secure authentication, product management, and order processing.

## 🚀 Tech Stack

**Frontend**
- React
- TypeScript
- HTML, CSS
- Vite

**Backend**
- Java 17
- Spring Boot
- Spring Data JPA
- Spring Security
- Hibernate
- Maven

**Database**
- MySQL

## ✨ Key Features

- User registration and authentication
- Product browsing and management
- Multi-vendor architecture
- Shopping cart and wishlist functionality
- Order management
- Secure backend APIs
- Database integration using Spring Data JPA and Hibernate

## ⚙️ Getting Started

### Prerequisites
- Java 17
- Node.js and npm
- MySQL
- Maven 3.9+

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Java-Fullstack.git
cd Java-Fullstack
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd Ecomm-springboot-backend
```

Configure your MySQL database credentials and other required properties in:

`src/main/resources/application.properties`

Run the Spring Boot application:

```bash
mvn spring-boot:run
```

Backend runs at:

`http://localhost:5454`

### 3. Frontend Setup

Open another terminal and navigate to:

```bash
cd Ecomm-react-tsx-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend runs at:

`http://localhost:5173`

## 📁 Project Structure

```text
Java-Fullstack/
│
├── Ecomm-springboot-backend/
│   ├── src/
│   └── pom.xml
│
└── Ecomm-react-tsx-frontend/
    ├── src/
    ├── public/
    └── package.json

**YOUR NAME**

