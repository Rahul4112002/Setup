# 🚀 FastAPI Learning Path

A step-by-step guide to learning FastAPI - from development environment setup to building production-ready applications with clean architecture.

---

## 📁 Project Structure

| Folder                                         | Description                                                      |
| ---------------------------------------------- | ---------------------------------------------------------------- |
| **01. Setting Up the Development Environment** | Initial Python project setup with `pyproject.toml` configuration |
| **02. Your First FastAPI App**                 | Basic FastAPI application with simple GET endpoint               |
| **03. FastAPI Clean Folder Structure**         | Production-ready project structure with modular architecture     |

---

## 📚 Module Details

### 01. Setting Up the Development Environment

- Basic Python project initialization
- `pyproject.toml` configuration for dependency management
- Simple "Hello World" script

### 02. Your First FastAPI App

- Introduction to FastAPI framework
- Creating your first API endpoint
- Basic route handling with `@app.get()`
- Running the development server

### 03. FastAPI Clean Folder Structure

A scalable project architecture following best practices:

```
app/
├── main.py           # Application entry point
├── db/
│   └── config.py     # Database configuration
├── users/
│   ├── models.py     # Database models
│   ├── routers.py    # API routes
│   ├── schemas.py    # Pydantic schemas
│   └── services.py   # Business logic
└── product/
    ├── models.py     # Database models
    ├── routers.py    # API routes
    ├── schemas.py    # Pydantic schemas
    └── services.py   # Business logic
```

---

## 🛠️ Tech Stack

- **Python 3.x**
- **FastAPI** - Modern, fast web framework
- **Pydantic** - Data validation
- **Uvicorn** - ASGI server

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/yourusername/fastapi-learning-path.git

# Navigate to a module
cd "01. Setting Up the Development Environment"

# Install dependencies
pip install -r requirements.txt

# Run the FastAPI app (for modules 02+)
uvicorn main:app --reload
```

---

## 📝 License

This project is for educational purposes.

---

⭐ **Star this repo if you find it helpful!**
