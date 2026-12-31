# Product Inventory Management System

A full-stack Product Inventory Management System built using **FastAPI, React, and PostgreSQL**. The application allows users to manage product records through a RESTful API and a React-based user interface.

## Features

- Add new products.
- View all available products.
- Retrieve product details by ID.
- Update existing product information.
- Delete products.
- Search products.
- Sort products by ID, name, price, and quantity.
- PostgreSQL database integration.
- REST API communication between frontend and backend.
- CORS configuration for frontend-backend integration.

## Tech Stack

**Backend**
- Python
- FastAPI
- SQLAlchemy
- Pydantic

**Frontend**
- React
- JavaScript
- Axios
- CSS

**Database**
- PostgreSQL

**Tools**
- Git and GitHub
- VS Code
- pgAdmin

## Project Structure

```text
product-inventory-management-system/
│
├── main.py
├── database.py
├── database_models.py
├── models.py
├── requirements.txt
├── .gitignore
│
└── frontend/
    ├── package.json
    ├── public/
    └── src/
```

## Getting Started

### Prerequisites

- Python installed
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Rahulramanandi/product-inventory-management-system.git
cd product-inventory-management-system
```

### 2. Set up the backend

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql+psycopg2://username:password@localhost:5432/inventory_db
```

Replace the username and password with your PostgreSQL credentials.

Create the `inventory_db` database in PostgreSQL before starting the application.

### 4. Run the backend

```bash
uvicorn main:app --reload
```

Backend URL:

`http://localhost:8000`

Interactive API documentation:

`http://localhost:8000/docs`

### 5. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
npm start
```

Frontend URL:

`http://localhost:3000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | Retrieve all products |
| GET | `/products/{product_id}` | Retrieve a product by ID |
| POST | `/products` | Add a new product |
| PUT | `/products/{product_id}` | Update a product |
| DELETE | `/products/{product_id}` | Delete a product |

## Future Enhancements

- Add authentication and authorization.
- Implement pagination.
- Add automated backend and frontend tests.
- Improve API validation and error handling.
- Deploy the application to a cloud platform.

## Author

**Rahul**

[GitHub](https://github.com/Rahulramanandi)
