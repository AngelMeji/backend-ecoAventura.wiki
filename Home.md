# **Welcome to the EcoAventura Project**
***

#  Backend - EcoAventura

Welcome to the official documentation for the EcoAventura Backend. This section serves as the technical reference for developers and contributors regarding the architecture, security, and deployment of the system’s core.

The backend manages business logic, data integrity, and communication between the frontend and external services (such as Gemini’s AI).

---

##  Documentation Contents

### Architecture
Explore the system’s internal structure:
- **Architectural Pattern**: Laravel’s native MVC (Model-View-Controller).
- **Organization**: Modular structure divided into API Controllers, Eloquent Models, and Migrations.
- **Data Flow**: RESTful requests pre-processed by middleware, validated in controllers, and persisted using the Eloquent ORM.
- **Integrations**: Database connection (SQLite/MySQL) and Google Generative AI services (Gemini).

###  Security Architecture
Measures implemented to protect the platform:
- **Authentication**: Laravel Sanctum (secure API tokens).
- **Authorization**: Role-based access control (RBAC): Admin, Partner, and User.
- **Protection**: 
  - Password hashing with Bcrypt.
  - Strict validation of input data.
  - SQL injection and XSS mitigation built into the framework.
  - Offensive language filter for user-generated content.
- **Environment Variables**: Secure management of API keys and credentials via the `.env` file.

###  Use Cases
Description of the main server workflows:
- **Users**: Registration, login, profile management, and password security.
- **Destinations (Places)**: Full lifecycle of a tourist destination (Draft → Pending → Approved).
- **Partners**: Automated application and privilege escalation system.
- **Interaction**: Moderated comments system and AI-powered tour guide chatbot.
- **Notifications**: Internal alerts regarding the status of partner requests.

###  API Documentation
Technical details for consuming endpoints:
- **Base URL**: `http://localhost:8000/api` (Development)
- **Key Endpoints**: 
  - [Notifications API Guide](file:///c:/Users/maike/OneDrive/Desktop/ecoAventura-backend/README_API_NOTIFICACIONES.md)
  - [Chatbot API Guide](file:///c:/Users/maike/OneDrive/Desktop/ecoAventura-backend/README_API_CHATBOT.md)

---

##  Quick Start Guide

### Prerequisites
- **Runtime**: PHP ^8.2
- **Database**: SQLite (development) / MySQL or PostgreSQL (production).
- **Tools**: Git, Composer, NPM (for asset compilation).

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/tu-usuario/ecoaventura-backend.git
   cd ecoaventura-backend
   ```
2. **Set environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your GEMINI_API_KEY and DB credentials
   ```
3. **Install dependencies**:
   ```bash
   composer install
   npm install
   ```
4. **Run migrations and seed**:
   ```bash
   php artisan key:generate
   php artisan migrate
   ```
5. **Start the development server**:
   ```bash
   php artisan serve
   ```

---

##  Monitoring and Performance
- **Logs**: Structured logs in `storage/logs/laravel.log`.
- **Cache**: Support for Redis/Database to optimize frequent queries via Laravel Cache.
- **Optimization**: Efficient queries using Eager Loading to avoid the N+1 problem.

##  License and References
- **License**: This project is licensed under the **MIT** license.
- **Technologies**: Laravel 12, Sanctum, Eloquent, Gemini AI.
- **References**: [PROJECT_REFERENCES.md](file:///c:/Users/maike/OneDrive/Desktop/ecoAventura-backend/PROJECT_REFERENCES.md).

---

##  Purpose of this Wiki
1. **Onboarding**: Facilitate the integration of new developers into the EcoAventura ecosystem.
2. **Standards**: Maintain architectural consistency and the use of Laravel best practices.
3. **Maintainability**: Ensure that new features adhere to security protocols and role-based access.

> [!TIP]
> **Need help?** If you find an error in the documentation or have technical questions, open an *Issue* in the repository or contact the backend administrator.

 *Thank you for building a sustainable future with EcoAventura.*



Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)