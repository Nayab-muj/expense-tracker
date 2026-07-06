# 💰 Expense Tracker

A full-stack **Expense Tracker** application built using **React**, **Node.js**, **Express**, and **SQLite (better-sqlite3)**. The application allows users to add, view, update, delete, filter, and summarize expenses with a clean and responsive interface.

---

# 📖 Overview

This project helps users manage their daily expenses by recording spending details such as title, amount, category, and date. It also provides monthly summaries grouped by category, pagination, and filtering to make expense tracking simple and efficient.

---

# 🚀 Features

* Add new expenses
* View all expenses
* Update existing expenses
* Delete expenses
* Filter expenses by category
* Monthly expense summary
* Pagination support
* Responsive user interface
* SQLite database
* RESTful API
* Postman Collection included

---

# 🛠️ Technologies Used

## Frontend

* React
* Vite
* CSS3

## Backend

* Node.js
* Express.js
* better-sqlite3
* CORS

## Database

* SQLite (`data.db`)

---

# 📁 Project Structure

```text
project/
│
├── backend/
│   ├── index.js
│   ├── data.db
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   └── index.css
│   └── package.json
│
└── README.md
```

---

# ⚙️ Installation

## Clone the repository

```bash
git clone <repository-url>
cd <project-folder>
```

---

## Start the Backend

```bash
cd backend
npm start
```

Backend runs at:

```
http://localhost:5000
```

---

## Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

# 💾 Database

The application automatically creates a SQLite database named:

```
data.db
```

The following table is created automatically if it does not already exist.

## expenses

| Column     | Type    | Description               |
| ---------- | ------- | ------------------------- |
| id         | INTEGER | Primary Key               |
| title      | TEXT    | Expense title             |
| amount     | REAL    | Expense amount            |
| category   | TEXT    | Expense category          |
| date       | TEXT    | Expense date (YYYY-MM-DD) |
| created_at | TEXT    | Record creation timestamp |

---

# 📡 REST API

## Add Expense

**POST**

```
/expenses
```

Example Request

```json
{
  "title": "Groceries",
  "amount": 450.50,
  "category": "Food",
  "date": "2026-07-06"
}
```

---

## Get Expenses

**GET**

```
/expenses
```

Optional Query Parameters

| Parameter | Description               |
| --------- | ------------------------- |
| page      | Page number               |
| limit     | Number of records         |
| category  | Filter by category        |
| month     | Filter by month (YYYY-MM) |

Example

```
GET /expenses?page=1&limit=10&category=Food&month=2026-07
```

---

## Monthly Summary

**GET**

```
/expenses/summary
```

Example

```
GET /expenses/summary?month=2026-07
```

Response

```json
{
  "month": "2026-07",
  "categories": [
    {
      "category": "Food",
      "total": 1200.5
    },
    {
      "category": "Transport",
      "total": 300
    }
  ],
  "grandTotal": 1500.5
}
```

---

## Update Expense

**PUT**

```
/expenses/:id
```

Example

```json
{
  "amount": 600
}
```

---

## Delete Expense

**DELETE**

```
/expenses/:id
```

---

# 📊 Expense Categories

The application supports the following categories:

* 🍔 Food
* 🚗 Transport
* 💡 Bills
* 🎬 Entertainment
* 📦 Other

---

# 🖥️ User Interface

The frontend includes:

* Add Expense form
* Monthly Summary section
* Summary bars by category
* Category filter
* Expense list
* Pagination controls
* Delete expense button

---

# 📄 Pagination

The expense list supports server-side pagination.

Example Response

```json
{
  "data": [],
  "page": 1,
  "limit": 10,
  "total": 25,
  "totalPages": 3
}
```

---

# 🧪 Testing

The backend APIs can be tested using:

* Postman
* Thunder Client
* Insomnia
* Browser (GET requests)

---

# 🎯 Learning Outcomes

This project demonstrates:

* React Hooks (`useState`, `useEffect`)
* REST API development
* CRUD operations
* Express routing
* SQLite database integration
* Pagination
* Filtering
* Monthly reporting
* React state management
* Fetch API
* Responsive CSS

---

# 🔮 Future Enhancements

* Edit expense from the frontend
* Search expenses by title
* Charts and graphs
* Export expenses to CSV
* Dark mode
* Budget tracking
* User authentication

---

# 👨‍💻 Author

Developed as a Full Stack Web Development project using React, Express, and SQLite (`better-sqlite3`).
# expense-tracker
