# BizitTrust Laravel Application - Setup Guide

## Prerequisites

Before you begin, ensure you have the following installed on your Windows machine:

1. **PHP 8.0.30** - [Download PHP](https://windows.php.net/download/)
2. **Composer** - [Download Composer](https://getcomposer.org/download/)
3. **XAMPP** - [Download XAMPP](https://www.apachefriends.org/download.html)
4. **Node.js & NPM** - [Download Node.js](https://nodejs.org/)

---

## Installation Steps

### 1. Install PHP 8.0.30

- Download PHP 8.0.30 (Thread Safe version) for Windows
- Extract to a folder (e.g., `C:\Users\User\php\php-8.0.30-Win32-vs16-x64`)
- Add PHP to your system PATH environment variable

### 2. Configure PHP Extensions

Open your `php.ini` file (usually located at `C:\Users\User\php\php-8.0.30-Win32-vs16-x64\php.ini`) and enable the following extensions by removing the semicolon (`;`) at the beginning of each line:

```ini
extension=pdo_mysql
extension=mysqli
extension=fileinfo
extension=gd
extension=mbstring
extension=exif
extension=curl
extension=openssl
```

**Save the file after making changes.**

### 3. Install Composer

- Download and install Composer from [getcomposer.org](https://getcomposer.org/download/)
- Verify installation: Open Command Prompt and run `composer -v`

### 4. Install XAMPP

- Download and install XAMPP
- Default installation path: `C:\xampp`

---

## Project Setup

### Step 1: Clone the Project

```bash
git clone <repository-url>
cd bizitrust
```

Or if you already have the project folder:

```bash
cd "D:\New folder\bizitrust"
```

### Step 2: Install Backend Dependencies

Run the following command to install PHP dependencies:

```bash
composer install --ignore-platform-reqs
```

### Step 3: Install Frontend Dependencies

Run the following command to install Node.js dependencies:

```bash
npm install
```

### Step 4: Set Up Environment File

Copy the `.env.example` file to `.env`:

```bash
cp .env.example .env
```

Or on Windows:

```bash
copy .env.example .env
```

### Step 5: Generate Application Key

```bash
php artisan key:generate
```

### Step 6: Start XAMPP Services

1. Open **XAMPP Control Panel**
2. Start **Apache** (for web server)
3. Start **MySQL** (for database)

### Step 7: Import Database

#### Option 1: Using Command Line (Recommended)

Open Command Prompt or PowerShell and run:

```bash
cd "D:\New folder\bizitrust"
"C:\xampp\mysql\bin\mysql.exe" -u root -e "CREATE DATABASE IF NOT EXISTS trustpatrick"
"C:\xampp\mysql\bin\mysql.exe" -u root trustpatrick < "database\backup\trustpatrick_01062023.sql"
```

#### Option 2: Using phpMyAdmin

1. Open your browser and go to `http://localhost/phpmyadmin`
2. Create a new database named `trustpatrick`
3. Click on the database, then go to the **Import** tab
4. Choose the file: `database/backup/trustpatrick_01062023.sql`
5. Click **Go** to import

**Note:** If you get a file size error in phpMyAdmin, use Option 1 (Command Line).

### Step 8: Configure Database Connection

Open the `.env` file and verify the database settings:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=trustpatrick
DB_USERNAME=root
DB_PASSWORD=
```

**Note:** If you have a MySQL password, add it to `DB_PASSWORD`.

### Step 9: Clear Cache (Optional but Recommended)

```bash
php artisan config:clear
php artisan cache:clear
```

### Step 10: Start the Laravel Development Server

```bash
php artisan serve
```

You should see:

```
Starting Laravel development server: http://127.0.0.1:8000
[Date] PHP 8.0.30 Development Server (http://127.0.0.1:8000) started
```

---

## Accessing the Application

- **Frontend:** Open your browser and navigate to `http://127.0.0.1:8000`
- **API Endpoint Example:** `http://127.0.0.1:8000/api/featured_experts?zip_codes[]=80264&service_category_codes[]=745-1R-2`

---

## Testing API Endpoints

### Example API Call

```
http://127.0.0.1:8000/api/featured_experts?zip_codes[]=80264&zip_codes[]=80293&service_category_codes[]=745-1R-2&service_category_codes[]=745-1R-3
```

You can test this URL directly in your browser or use tools like:
- **Postman**
- **cURL**
- **Thunder Client** (VS Code extension)

---

## Common Issues & Solutions

### Issue 1: "could not find driver" Error

**Solution:** Enable PDO MySQL extension in `php.ini`:

```ini
extension=pdo_mysql
extension=mysqli
```

Restart the Laravel server after making changes.

### Issue 2: "PHP Fileinfo extension must be installed/enabled"

**Solution:** Enable fileinfo extension in `php.ini`:

```ini
extension=fileinfo
extension=gd
```

Restart the Laravel server after making changes.

### Issue 3: Port 8000 Already in Use

**Solution:** Use a different port:

```bash
php artisan serve --port=8080
```

### Issue 4: Database Import File Too Large (phpMyAdmin)

**Solution:** Use the command line method:

```bash
"C:\xampp\mysql\bin\mysql.exe" -u root trustpatrick < "database\backup\trustpatrick_01062023.sql"
```

---

## Building Frontend Assets (Optional)

If you make changes to CSS/JS files, you may need to compile them:

### For Development (with watch mode):

```bash
npm run dev
```

### For Production:

```bash
npm run prod
```

---

## Stopping the Server

To stop the Laravel development server, press `Ctrl + C` in the terminal where it's running.

To stop XAMPP services, open XAMPP Control Panel and click **Stop** for Apache and MySQL.

---

## Project Structure

```
bizitrust/
├── app/                    # Application core files
├── config/                 # Configuration files
├── database/              
│   ├── backup/            # SQL backup files
│   ├── migrations/        # Database migrations
│   └── seeders/           # Database seeders
├── public/                # Public assets
├── resources/             # Views, JS, CSS
├── routes/                # Route definitions
├── storage/               # Storage files
├── vendor/                # Composer dependencies
├── .env                   # Environment configuration
├── composer.json          # PHP dependencies
├── package.json           # Node.js dependencies
└── artisan               # Laravel CLI
```

---

## Additional Commands

### Clear All Cache

```bash
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

### Check Laravel Version

```bash
php artisan --version
```

### List All Routes

---
