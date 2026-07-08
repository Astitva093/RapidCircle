# FastAPI Photo & Video Sharing API

A FastAPI-based backend application for photo and video sharing that demonstrates user authentication, image uploads using ImageKit, and RESTful API development.

> This project was built by following and extending a FastAPI tutorial for learning backend development and modern API design.

---

## Features

- User Authentication
- Image Upload using ImageKit
- FastAPI REST API
- Interactive API Documentation (Swagger UI)
- SQLite Database
- Environment Variable Configuration
- Streamlit Frontend Support

---

## Tech Stack

- Python 3.13
- FastAPI
- Uvicorn
- FastAPI Users
- SQLAlchemy
- SQLite
- ImageKit
- Streamlit

---

## Project Structure

```
FastAPIPhotoVideoSharing/
│
├── app/
│   ├── app.py
│   ├── auth.py
│   ├── database.py
│   ├── images.py
│   ├── models.py
│   └── ...
│
├── main.py
├── frontend.py
├── pyproject.toml
├── .env.example
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/Astitva093/RapidCircle.git
cd RapidCircle
```

### Create a virtual environment

```bash
python -m venv .venv
```

Activate it

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

### Install dependencies

Using uv

```bash
uv sync
```

or using pip

```bash
pip install -e .
```

---

## Environment Variables

Create a `.env` file in the project root.

```
IMAGEKIT_PRIVATE_KEY=YOUR_PRIVATE_KEY
IMAGEKIT_PUBLIC_KEY=YOUR_PUBLIC_KEY
IMAGEKIT_URL=YOUR_IMAGEKIT_URL
```

---

## Run the Application

```bash
python main.py
```

The server starts at

```
http://127.0.0.1:8000
```

---

## API Documentation

Swagger UI

```
http://127.0.0.1:8000/docs
```

ReDoc

```
http://127.0.0.1:8000/redoc
```

---

## Learning Objectives

This project helped me understand:

- FastAPI application structure
- REST API development
- Authentication workflows
- Environment variable management
- Image hosting with ImageKit
- Modern Python project management using `pyproject.toml`
- Virtual environments and dependency management

---

## Future Improvements

- JWT Authentication
- Video Upload Support
- Like & Comment System
- User Profiles
- Cloud Database Integration
- Docker Deployment

---

## License

This repository is intended for educational purposes.
