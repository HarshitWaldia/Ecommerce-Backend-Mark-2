FastAPI E-Commerce Backend

A scalable and high-performance E-Commerce REST API built using FastAPI, PostgreSQL, and SQLAlchemy.

🚀 Key Features

🔐 JWT-based Authentication & Authorization

👤 User Account & Profile Management

🛍️ Product CRUD Operations

🏷️ Category Management

🛒 Shopping Cart System

💳 Account & Order Handling

🔄 Alembic Migrations

✅ Request Validation with Pydantic

🔒 Secure Password Hashing with BCrypt

✉️ Email format validation

🧠 Tech Stack
Component	Technology
Framework	FastAPI
Database	PostgreSQL
ORM	SQLAlchemy
Migrations	Alembic
Validation	Pydantic
Authentication	JWT
Server	Uvicorn
Password Security	BCrypt
Python Version	Python 3.11+
📦 Setup Instructions
1️⃣ Clone Repository
git clone https://github.com/aryantyagi0/ecommerce_fastapi.git myproject
cd Ecommerce-Backend-Mark-2

2️⃣ Create Virtual Environment
python3 -m venv venv


Activate it:

Windows:

venv\Scripts\activate


macOS/Linux:

source venv/bin/activate

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Configure Environment Variables

Create a .env file in the project root:

DATABASE_URL=postgresql://username:password@localhost:5432/dbname
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

5️⃣ Apply Migrations
python migrate.py

6️⃣ Start Server
python run.py


API available at: http://127.0.0.1:8089

📚 API Documentation
Tool	URL
Swagger UI	/docs
ReDoc	/redoc
📂 Project Structure
├── alembic/            # DB migrations
├── app/
│   ├── core/          # config & security
│   ├── db/            # database setup
│   ├── models/        # SQLAlchemy models
│   ├── routers/       # API routes
│   ├── schemas/       # Pydantic schemas
│   ├── services/      # Business logic
│   └── utils/         # Helpers & utilities
├── requirements.txt
├── main.py
└── README.md

✅ Available Endpoints
🔐 Auth

POST /auth/register

POST /auth/login

👤 Users

GET/PUT/DELETE /users/{id}

GET /users/

🛍️ Products

CRUD /products/

🏷️ Categories

CRUD /categories/

🛒 Cart

GET /carts/

POST /carts/add

PUT /carts/{item_id}

DELETE /carts/{item_id}

💳 Accounts

GET/POST/PUT/DELETE /accounts/

🤝 Contributing

Fork the repo

Create a branch

Commit changes

Submit a PR

👨‍💻 Author

Aryan Tyagi

GitHub: https://github.com/aryantyagi0

🙏 Thanks To

The FastAPI team

SQLAlchemy & Alembic community

All contributors & users
