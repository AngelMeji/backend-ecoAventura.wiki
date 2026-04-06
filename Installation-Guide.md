#  Installation Guide - EcoAventura Backend

Follow these steps to set up and run the EcoAventura backend development environment.

---

##  Prerequisites

Make sure you have the following installed on your system:
- **PHP** (Version 8.2 or higher recommended)
- **Composer** (PHP dependency manager)
- **SQLite** or **MySQL** (Database)
- **Git**

---

##  Installation Steps

### 1. Clone the Repository
Go to the folder where you want to host the backend and run:
```bash
git clone https://github.com/TU_USUARIO/ecoAventura-backend.git
cd ecoAventura-backend
```

### 2. Install PHP Dependencies
Run the Composer command to install Laravel and its libraries:
```bash
composer install
```

### 3. Configure the Environment File
Create a copy of the example file and configure your credentials:
```bash
cp .env.example .env
```
Then, generate the application key:
```bash
php artisan key:generate
```

### 4. Configure the Database
If you are using **SQL** (recommended for rapid development and intended for the project):
1. Make sure your `.env` file contains: `DB_CONNECTION=mysql`.
2. Create the database file (if it doesn’t exist):
   - On Windows: `type nul > database/database.mysql`
   - On Linux/Mac: `touch database/database.mysql`

### 5. Run Migrations and Seeders
Create the database:
```bash
CREATE DATABASE your_database;
```

Create the database tables and insert the initial data (categories, etc.):
```bash
php artisan migrate:fresh --seed
```

### 6. Configure the Gemini API Key (Optional for Chatbot)
In your `.env` file, add your Google Gemini API key so the chatbot works:
```env
GEMINI_API_KEY=your_key_here
```

### 7. Start the Server
Run the local development server:
```bash
php artisan serve
```
The backend will be available at `http://localhost:8000`.

---

##  Useful Development Commands

- `php artisan route:list`: View all available endpoints.
- `php artisan make:controller ControllerName`: Create a new controller.
- `php artisan tinker`: Interactive environment for testing PHP code with the database.
- `php artisan storage:link`: Creates a symbolic link so that uploaded images are visible.

---

**IMPORTANT:** For the backend to work correctly, the frontend server must be running. 

>  Detailed instructions for installing and configuring the **frontend (React)** server can be found in the **Frontend Repository Wiki** or in its corresponding `README.md` file.


---
*API Server Technical Documentation - EcoAventura 2026*


Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)