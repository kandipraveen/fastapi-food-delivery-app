# 🍔 FastAPI Food Delivery Backend

## 🚀 Project Overview
This project is a fully functional Food Delivery Backend system built using FastAPI. It demonstrates real-world backend development concepts such as API design, data validation, CRUD operations, and workflow handling.

---

## ✨ Features

### 🔹 Core APIs
- Home route
- Get all menu items
- Get item by ID
- Menu summary & analytics

### 🔹 Data Validation
- Pydantic models for request validation
- Field constraints (min_length, gt, le)
- Error handling for invalid inputs

### 🔹 CRUD Operations
- Add new menu items
- Update existing items
- Delete items
- Proper status codes (201, 404, etc.)

### 🔹 Helper Functions
- Item lookup logic
- Bill calculation
- Filtering logic

### 🔹 Multi-Step Workflow
- Add items to cart
- View cart with total
- Checkout system (Cart → Orders)

### 🔹 Advanced APIs
- 🔍 Search (by keyword)
- ↕️ Sorting (price, name, category)
- 📄 Pagination (page & limit)
- 🔄 Combined browsing (search + sort + pagination)

---

## 🛠 Tech Stack

- **Language:** Python  
- **Framework:** FastAPI  
- **Server:** Uvicorn  
- **Validation:** Pydantic  
- **Testing:** Swagger UI  

---

## 📂 Project Structure

```
fastapi-food-delivery-app/
│
├── main.py
├── requirements.txt
├── README.md
└── screenshots/
```

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/fastapi-food-delivery-app.git
cd fastapi-food-delivery-app
```

### 2️⃣ Create Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Server
```bash
uvicorn main:app --reload
```

### 5️⃣ Open Swagger UI
```
http://127.0.0.1:8000/docs
```

---

## 📸 Screenshots

All API endpoints have been tested and documented using Swagger UI.  
Screenshots are available in the `screenshots/` folder.

---

## 🎯 Learning Outcomes

- Built RESTful APIs using FastAPI  
- Implemented request validation using Pydantic  
- Designed CRUD-based backend system  
- Developed multi-step workflows (Cart → Checkout)  
- Implemented search, sorting, and pagination  
- Practiced API testing using Swagger  

---

## 🙌 Acknowledgement

This project was completed as part of the FastAPI Internship Program at  
Innomatics Research Labs.

---

## 📌 Author

**Praveen Kumar Kandi**    

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!
