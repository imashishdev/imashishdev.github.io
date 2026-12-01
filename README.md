
## 📚📚 DAILY DIARY
## WEB DEVELOPMENT TRAINING

**Student Name:** Ashish Kumar  
**Course:** B.Tech – Computer Science & Engineering  
**Training Organization:** A2IT InternEdge  
**Training Period:** 25 June 2026 – 25 July 2026  
**Training Domain:** Web Development.

**Project Title:** Athenaeum – Smart Online Library Management System
**Technologies:** HTML, CSS, JavaScript, React, Node.js, Express.js, MongoDB
**Tools:** VS Code, Git, GitHub, Postman

## Day-wise Short Notes

### Week 1: Web Development Fundamentals

| Day | Topics Covered |
|---|---|
| Day 1 | Introduction to web development, training objectives, and the Athenaeum project. |
| Day 2 | HTML basics, document structure, headings, paragraphs, links, and images. |
| Day 3 | HTML forms, input fields, tables, and semantic elements. |
| Day 4 | CSS fundamentals, selectors, colors, fonts, and styling. |
| Day 5 | CSS box model, Flexbox, and responsive page layouts. |

### Week 2: JavaScript and Frontend Development

| Day | Topics Covered |
|---|---|
| Day 6 | JavaScript variables, data types, operators, and functions. |
| Day 7 | DOM manipulation, event handling, and form validation. |
| Day 8 | Introduction to React, components, JSX, and project setup. |
| Day 9 | React props, state, and event handling. |
| Day 10 | Created the initial Athenaeum frontend and designed responsive pages. |

### Week 3: Backend and Database Development

| Day | Topics Covered |
|---|---|
| Day 11 | Introduction to Node.js and backend development. |
| Day 12 | Express.js setup, routing, and REST API fundamentals. |
| Day 13 | MongoDB basics, collections, documents, and database operations. |
| Day 14 | Connected the backend with MongoDB and developed API endpoints. |
| Day 15 | Integrated frontend and backend features and explored authentication and security. |

### Week 4: Project Development and Testing

| Day | Topics Covered |
|---|---|
| Day 16 | Developed book catalogue and search features for Athenaeum. |
| Day 17 | Worked on borrowing features and reading-progress tracking. |
| Day 18 | Developed the admin dashboard and refined the user interface. |
| Day 19 | Tested application features, debugged errors, and improved functionality. |
| Day 20 | Reviewed the project, prepared documentation, and organized the code on GitHub. |

## Project Summary

During the training, I learned the fundamentals of frontend and backend web development and applied them to **Athenaeum – Smart Online Library Management System**. The project helped me practice building responsive interfaces, working with APIs, managing database operations, testing application features, and using GitHub for version control.

## Skills Gained

- HTML, CSS, and JavaScript
- React frontend development
- Node.js and Express.js backend development
- MongoDB database operations
- API integration and testing
- Git and GitHub version control
- Debugging and project documentation and gain practical knowledge of frontend technologies. It also encouraged me to apply my learning through the development of smart library management system.

## Challenges and Learning

During the learning process, I worked on understanding programming concepts, webpage styling and JavaScript functionality. Practicing these technologies helped me improve my coding knowledge and problem-solving skills.

## Conclusion

This learning experience helped me understand the fundamentals of web development and gain practical knowledge of frontend technologies. It also encouraged me to apply my learning through the development of smart library management system.

---


## 💻💻 PROJECT

# Athenaeum - Smart Online Library Management System for Students (MERN Stack)

A modern, responsive full-stack **MERN** (MongoDB, Express, React, Node.js) Online Library Management System engineered specifically for university students and library administrators.

Featuring live internet book discovery powered simultaneously by **Google Books API** and **Open Library API**, legal in-app reading, download privileges, circulation management, reading progress bookmarks, and student & admin operational consoles.

---

## 🌟 Key Features

### 🎓 1. Student Experience
- **Authentication & Security:** Register student accounts, institutional JWT authentication, and bcrypt password hashing.
- **Dynamic Internet Discovery:** Live book search across Google Books and Open Library by title, author, category/subject, and ISBN.
- **Unified Filtering:** Filter by academic discipline and publication year, toggle between responsive Grid and List layouts.
- **In-App Legal Reader:** Integrated reader with reading progress percentage tracking and page bookmarks.
- **Direct Legal Downloads:** Instant access to public domain PDF/EPUB downloads where permitted by providers.
- **Borrowing Desk:** Borrow books with real-time inventory copy tracking and due-date countdowns.
- **Student Dashboard:** "Continue Reading" widget, recommended academic titles, most borrowed volumes, subject explorers, and reading history metrics.
- **Personal Library Sanctuary:** Track active book loans, returned loan archives, reading progress, and saved favourites.
- **Profile Management:** Update department, phone number, contact info, and change password.

### 🛡️ 2. Admin & Librarian Experience
- **Institutional Operations Console:** High-level overview with key performance metrics, circulation capacity percentage, and real-time audit trails.
- **Catalog Management:** Add manual physical/digital book records, edit descriptions and bibliographic metadata, adjust available copies, and delete records.
- **Web Discovery Import:** Search Google Books and Open Library and save external books directly into the local library catalog with customized copy quantities.
- **Circulation Desk:** Review all active, overdue, and returned student loans, process returns in one click, and grant 7-day loan extensions.
- **Student Patron Directory:** View registered students, inspect active loans, suspend or reinstate library privileges, and manage accounts.

---

## 💻 Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Tailwind CSS v4, Lucide React, Motion |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB with Mongoose + Embedded persistent file fallback (`.data/library_db.json`) |
| **Authentication** | JSON Web Tokens (JWT), bcrypt password hashing, Role-Based Access Control |
| **External APIs** | Google Books API, Open Library API |

---

## 🚀 Quick Start & Installation

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- MongoDB (optional: an embedded persistent file store runs automatically if no MongoDB URI is set)

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Key configuration parameters:
```env
PORT=3000
MONGODB_URI="mongodb://localhost:27017/library_db"
JWT_SECRET="your_jwt_secret_key"
```

### 3. Launch Development Server
```bash
npm run dev
```
Open your browser at `http://localhost:3000`.

---

## 🔑 Pre-Seeded Demo Credentials

The system includes pre-seeded demo accounts with working loan histories and reading progress:

| Role | Email | Password | Name | Focus |
| :--- | :--- | :--- | :--- | :--- |
| **Student** | `student@library.edu` | `student123` | Alex Rivera | Computer Science & AI |
| **Librarian (Admin)** | `admin@library.edu` | `admin123` | Dr. Eleanor Vance | Chief Librarian |

*Tip: Use the **Demo Role Quick-Switch** banner at the top of the app to instantly toggle between Student and Admin views.*

---

## 📡 REST API Reference

The full interactive API documentation is embedded directly inside the app under the **API Reference** tab.

### Summary of Core Routes:
- `POST /api/auth/register` — Student account registration
- `POST /api/auth/login` — Sign in and issue JWT token
- `GET /api/auth/me` — Current user profile
- `GET /api/books/search` — Unified search across Google Books, Open Library, and local catalog
- `GET /api/books/:id` — Book details and reading/download links
- `POST /api/books/save-external` — Admin save external book to library
- `POST /api/borrows/borrow` — Student book checkout
- `POST /api/borrows/return` — Return borrowed volume
- `GET /api/borrows/my-borrows` — Student active and past loans
- `GET /api/reading/my-history` — Reading bookmarks and progress
- `POST /api/reading/progress` — Save reading page and completion percentage
- `GET /api/admin/stats` — Admin dashboard analytics and audit log
- `GET /api/admin/students` — Student directory and account status
- `PATCH /api/admin/students/:id/status` — Toggle student account active/suspended
