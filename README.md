# Zhi Shen Wen Yang — TCM Consultation Platform

English | [中文](README.zh-CN.md)

Zhi Shen Wen Yang is a full-stack web application for traditional Chinese medicine (TCM) consultations and everyday wellness. Patients can submit consultations, doctors can claim and respond to cases by department, and administrators can manage accounts, consultations, content, and data. The platform also offers wellness articles, therapeutic food recommendations, and AI-assisted wellness Q&A.

The project separates its frontend and backend and can be used to practice Java backend development, Vue frontend development, access control, business workflow modeling, and Git/GitHub collaboration. The application interface and the additional documentation are currently in Chinese.

## Features

- **Patients:** register and sign in, submit consultations, follow progress and doctor replies, browse articles and food recommendations, and ask wellness questions with an optional consultation as context.
- **Doctors:** apply to join, claim consultations from a department pool, reply and update case status, and filter cases by department, status, or urgency.
- **Administrators:** review doctor applications, manage users and doctors, schedule and assign consultations, manage articles and recipes, view platform statistics, and filter and export consultation data to CSV.
- **AI Q&A:** connect to the DashScope OpenAI-compatible API, stream responses, persist conversations and messages, and store recommendations for further reading within the site.

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.2, Spring Security, MyBatis-Plus |
| Database | MySQL |
| Authentication | JWT, BCrypt |
| Frontend | Vue 3, Vite, Pinia, Vue Router, Element Plus, Axios |
| AI | Alibaba Cloud DashScope OpenAI-compatible API |
| Testing | JUnit 5, Spring Boot Test, Vitest |
| Build tools | Maven, npm |

## Repository layout

```text
backend/    Spring Boot backend
frontend/   Vue 3 frontend
docs/       Project reports, development notes, and content roadmap
README.md       English project overview
README.zh-CN.md Chinese project overview
```

## Requirements

- JDK 17 and Maven 3.8+
- Node.js 18+ and npm
- MySQL 8.0+ or a compatible version

## Getting started

Run the following commands from the repository root unless otherwise stated.

### 1. Initialize the database

For Windows Command Prompt (CMD):

```cmd
cd backend
mysql -u root -p < src/main/resources/schema.sql
```

For PowerShell, use the MySQL client's `source` command instead of input redirection:

```powershell
cd backend
mysql -u root -p -e "source src/main/resources/schema.sql"
```

Apply any subsequent SQL scripts in `backend/src/main/resources/migration/` in their functional or creation order as needed. See the [backend README](backend/README.md) for more information.

### 2. Configure the backend

Set local environment variables; do not commit real credentials. For example, in PowerShell:

```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
$env:JWT_SECRET="please_change_to_a_long_random_secret"
$env:DASHSCOPE_API_KEY="your_dashscope_api_key"
$env:DASHSCOPE_MODEL="qwen-plus"
```

The DashScope API key is optional for starting the application. Without it, AI Q&A uses fallback behavior or reports that the service is unavailable. See the [backend configuration](backend/src/main/resources/application.yml) and [backend README](backend/README.md) for details.

### 3. Start the backend

From the `backend` directory:

```powershell
mvn spring-boot:run
```

The default backend address is `http://localhost:8080`.

### 4. Start the frontend

From the repository root, in a separate terminal:

```powershell
cd frontend
npm install
npm run dev
```

The default frontend address is `http://localhost:5173`.

## Local demo accounts

The local demo data provides these doctor accounts:

```text
doctor_general
doctor_internal
doctor_gynecology
doctor_pediatrics
doctor_tuina
```

Their initial password is `doctor123456`, for local demonstration only. An administrator account is provided by the database initialization data. For a real deployment, change default account passwords and configure a new `JWT_SECRET` immediately.

## Tests and builds

Run these commands in separate terminals or return to the repository root between sections.

```powershell
# Backend tests and package
cd backend
mvn test
mvn clean package
```

```powershell
# Frontend tests and production build
cd frontend
npm test
npm run build
```

## Deployment notes

A minimal deployment package typically contains the backend JAR, `frontend/dist/`, the database schema and required migrations, startup scripts, and environment-variable examples. Do not include `.git/`, `node_modules/`, frontend build caches, temporary backend build files, `.env` files, real uploads, database backups, or local IDE settings.

## Further documentation

The following documents are in Chinese:

- [Project description](docs/PROJECT_DESCRIPTION_REPORT.md)
- [Development report](docs/PROJECT_DEVELOPMENT_REPORT.md)
- [Content sources and product roadmap](docs/CONTENT_SOURCE_AND_PRODUCT_ROADMAP.md)
- [Frontend plan and design notes](docs/FRONTEND_PLAN.md)
- [Git and GitHub practice guide](docs/中医问诊与养生平台_Git与GitHub双线实战指南.md)

## Security and responsible use

- Never commit `.env` files, database passwords, JWT secrets, or API keys.
- Change default account passwords before deployment.
- AI responses are for general wellness reference and do not replace medical diagnosis or treatment.
- Exported data may contain personal information; add appropriate auditing and access controls for real deployments.
