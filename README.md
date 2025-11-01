# FastAPI E-commerce API

A robust and scalable E-commerce REST API built with FastAPI, PostgreSQL, and SQLAlchemy.

## Features

- 🔐 JWT Authentication
- 👤 User Management
- 🛍️ Product Management
- 🛒 Shopping Cart Functionality
- 📦 Category Management
- 💳 Account Management
- 🔄 Database Migrations with Alembic
- 📝 Input Validation with Pydantic
- 🔒 Password Hashing with BCrypt
- 📧 Email Validation

## Tech Stack

- **FastAPI**: Modern, fast web framework for building APIs with Python
- **PostgreSQL**: Advanced open-source relational database
- **SQLAlchemy**: SQL toolkit and ORM for Python
- **Alembic**: Database migration tool
- **Pydantic**: Data validation using Python type annotations
- **JWT**: JSON Web Token for secure authentication
- **Uvicorn**: Lightning-fast ASGI server
- **BCrypt**: Password hashing
- **Python 3.11+**: Modern Python runtime

## Prerequisites

- Python 3.11 or higher
- PostgreSQL database
- Virtual environment (recommended)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/HarshitWaldia/Ecommerce-Backend-Mark-2.git
   cd Ecommerce-Backend-Mark-2
   ```

2. Create a virtual environment:
   ```bash
   python3 -m venv venv
   ```

3. Activate the virtual environment:
   ```bash
   # On Windows
   venv\Scripts\activate
   
   # On macOS and Linux
   source venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

5. Create a `.env` file in the root directory with the following variables:
   ```env
   DATABASE_URL=postgresql://username:password@localhost:5432/dbname
   SECRET_KEY=your_secret_key_here
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   ```

## Running the Application

1. Run Alembic migrations:
   ```bash
   python migrate.py
   ```
   This will apply any pending database migrations.

2. Start the FastAPI development server:
   ```bash
   python run.py
   ```
   The API will be accessible at `http://127.0.0.1:8000`

2. Access the interactive API documentation:
   - Swagger UI: `http://localhost:8000/docs`
   - ReDoc: `http://localhost:8000/redoc`

## API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /auth/register` - User registration

### Users
- `GET /users/` - List all users
- `GET /users/{user_id}` - Get user details
- `PUT /users/{user_id}` - Update user
- `DELETE /users/{user_id}` - Delete user

### Products
- `GET /products/` - List all products
- `POST /products/` - Create new product
- `GET /products/{product_id}` - Get product details
- `PUT /products/{product_id}` - Update product
- `DELETE /products/{product_id}` - Delete product

### Categories
- `GET /categories/` - List all categories
- `POST /categories/` - Create new category
- `GET /categories/{category_id}` - Get category details
- `PUT /categories/{category_id}` - Update category
- `DELETE /categories/{category_id}` - Delete category

### Shopping Cart
- `GET /carts/` - Get user's cart
- `POST /carts/add` - Add item to cart
- `PUT /carts/{item_id}` - Update cart item
- `DELETE /carts/{item_id}` - Remove item from cart

### Accounts
- `GET /accounts/` - Get account details
- `POST /accounts/` - Create account
- `PUT /accounts/{account_id}` - Update account
- `DELETE /accounts/{account_id}` - Delete account

## Project Structure

```
├── alembic/              # Database migrations
├── app/
│   ├── core/            # Core functionality
│   ├── db/             # Database configuration
│   ├── models/         # SQLAlchemy models
│   ├── routers/        # API routes
│   ├── schemas/        # Pydantic models
│   ├── services/       # Business logic
│   └── utils/          # Utility functions
├── requirements.txt     # Project dependencies
├── main.py             # Application entry point
└── README.md           # Project documentation
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 👨‍💻 Author

**Harshit Waldia**

- GitHub: [@HarshitWaldia](https://github.com/HarshitWaldia)
- LinkedIn: [Harshit Waldia](https://www.linkedin.com/in/harshit-waldia/)

## 🙏 Acknowledgments

- The amazing FastAPI team for providing such an excellent framework.
- The SQLAlchemy and Alembic communities for their powerful database tools.
- All contributors and users of this project – thank you for your support!

## Support

For support, please open an issue in the GitHub repository or contact the maintainers.