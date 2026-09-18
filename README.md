# Node.js Intern Assignment - Inventory Management System

This is a REST API to manage product inventory built using Node.js, Express.js, and MongoDB.

## Technology Stack
- Node.js
- Express.js
- MongoDB (Mongoose)

## Prerequisites
- Node.js installed
- MongoDB running locally or remotely

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <your-github-repo-url>
   cd cfd-bac
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   - Copy the `.env.example` file to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Update `.env` with your own MongoDB URI if needed.

4. **Run the server:**
   - For development (with nodemon):
     ```bash
     npm run dev
     ```
   - The server will start on `http://localhost:5000`.

## APIs Available
- **POST `/products`**: Create a new product.
- **GET `/products`**: Retrieve a list of all products.
- **POST `/products/purchase`**: Purchase a product. Reduces stock.
- **POST `/products/restock`**: Restock a product. Increases stock.
- **GET `/products/:productId/history`**: Retrieve transaction history (purchases and restocks) for a specific product.
