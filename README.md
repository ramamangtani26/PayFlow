# PayFlow — Payroll & Advance Management System

A full-stack payroll and employee management application, built to digitize a paper-based salary-advance process for a real business. It records advances given to employees and automatically deducts them during payroll to compute the exact payable salary, covering everything from the relational database and REST API to a deployed, responsive frontend.

**Live Demo:** [ems-full-stack-nine.vercel.app](https://ems-full-stack-nine.vercel.app)

---

## 🚀 Features

- **Advance Management** — record salary advances and auto-deduct them during payroll to calculate the exact payable salary
- **Employee Management** — add, view, search, filter, and manage employee records (name, contact info, address, salary, joining date, department)
- **Department Management** — create and organize departments
- **Dashboard Insights** — total employees, highest/lowest/average salary, department-wise employee count
- **Search & Filter** — filter employees by name, department, and salary range
- **Authentication** — simple login gate to access the dashboard
- **REST API** — documented with Swagger/OpenAPI
- **Responsive UI** — clean, modern interface built with React

---

## 🛠️ Tech Stack

**Backend**
- Java 17
- Spring Boot 3.3.4
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven
- Springdoc OpenAPI (Swagger UI)

**Frontend**
- React (Vite)
- Axios
- React Router

**Deployment**
- Backend: [Render](https://render.com) (Docker)
- Frontend: [Vercel](https://vercel.com)
- Database: Render PostgreSQL

---

## 📁 Project Structure

```
EMS-FULL-STACK/
├── ems-backend/          # Spring Boot REST API
│   ├── src/main/java/com/ems/
│   │   ├── config/       # CORS & OpenAPI configuration
│   │   ├── controller/   # REST controllers (Auth, Employee, Department)
│   │   ├── dto/          # Data transfer objects
│   │   ├── entity/       # JPA entities
│   │   ├── exception/    # Global exception handling
│   │   ├── mapper/       # Entity ↔ DTO mappers
│   │   ├── repository/   # Spring Data JPA repositories
│   │   └── service/      # Business logic
│   └── src/main/resources/
│       └── application.properties
│
└── ems-frontend/         # React + Vite SPA
    └── src/
        ├── api/          # Axios client & API calls
        ├── components/   # Reusable UI components
        ├── context/      # React context (auth state, etc.)
        └── pages/         # Page-level components
```

> The repository and folder names (`EMS-FULL-STACK`,
