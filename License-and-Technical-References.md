# License and Technical References

This section describes the license under which the **EcoAventura** project is distributed, as well as the main technical references used during its development.

---

## Project License

 **License**: The project is licensed under the [MIT](https://opensource.org/licenses/MIT) license, which permits the use, copying, modification, and distribution of the software for academic and educational purposes, provided that the copyright notice and the original license are retained.
- **Official Documentation**:
  - [Laravel Documentation](https://laravel.com/docs)
  - [Google Gemini API Reference](https://ai.google.dev/docs)
  - [Sanctum Security Guide](https://laravel.com/docs/11.x/sanctum)

This license was selected for its simplicity and compatibility with open-source projects and educational environments.

---

## Technology Stack

- **Language**: [PHP ^8.2](https://www.php.net/)
- **Framework**: [Laravel 12.0](https://laravel.com/) (Latest stable version)
- **Authentication**: [Laravel Sanctum 4.2](https://laravel.com/docs/sanctum) (Token-based authentication for APIs).
- **Database**: 
  - Development: SQLite (Default in `.env.example`).
  - Production: Compatible with MySQL / PostgreSQL.
- **Artificial Intelligence**: [Google Gemini Pro / Flash](https://ai.google.dev/) (`gemini-flash-latest` model).
- **Dependency Management**: [Composer](https://getcomposer.org/).

---

## Main Dependencies (`composer.json`)

### Production
- `laravel/framework`: System core.
- `laravel/sanctum`: Session and API token management.
- `waad/laravel-profanity-filter`: Profanity filter for reviews and place names.

---

## Development Tools

- **Composer**: Dependency manager for PHP projects.
- **Laravel Artisan**: Command-line tool for development and maintenance tasks.
- **Visual Studio Code**: Source code editor.
- **Postman**: Tool for testing and validating API endpoints.
- **Git**: Distributed version control.
- **GitHub**: Repository for the project’s source code and documentation.

---

## Runtime Environment

- **Local environment (localhost)**
- Local server (XAMPP, Laragon, or similar)
- Configuration via environment variables (`.env`)

---

### Development and Testing
- `pestphp/pest`: Advanced testing framework.
- `laravel/breeze`: Authentication starter kit (used as a base).
- `fakerphp/faker`: Generation of mock data for testing.

---

## Critical Environment Variables (`.env`)

For the system to function correctly, the following keys must be configured:

```env
# App Configuration
APP_NAME=EcoAventura
APP_KEY=base64:... # Generated with php artisan key:generate

# Database
DB_CONNECTION=sqlite # or mysql

# Artificial Intelligence
GEMINI_API_KEY=your_api_key_here # Required for the Chatbot
```

---

## Folder Architecture

- `app/Http/Controllers/Api/`: Controllers that handle REST requests.
- `app/Models/`: Definitions of the tables and their relationships (User, Place, PartnerRequest).
- `routes/api.php`: Definition of all routes and their security middleware.
- `database/migrations/`: Version-controlled database structure.
- `database/seeders/`: Initial data for testing.

---
