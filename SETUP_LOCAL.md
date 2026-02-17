# Local Setup Guide for Hi.Events

This guide will help you complete the local setup without Docker.

## ✅ Completed Steps

1. ✅ Created backend `.env` file
2. ✅ Created frontend `.env` file
3. ✅ Configured backend `.env` for local development:
   - Database: `localhost:5432` with database `hi_events` (username: `nani`)
   - App URL: `http://localhost:8000`
   - Frontend URL: `http://localhost:5678`
   - Storage: Using local filesystem (public/local)
   - Mail: Using log driver for local testing
4. ✅ Configured frontend `.env` for local development:
   - API URLs: `http://localhost:8000/api`
   - Frontend URL: `http://localhost:5678`

## 📋 Prerequisites Status

- ✅ PostgreSQL: Installed (v14.19)
- ✅ Node.js: Installed (v24.9.0)
- ✅ Yarn: Installed (v1.22.22)
- ⚠️ PHP: **Installed but wrong version** - You have PHP 8.5.3, but need PHP 8.2-8.4 (composer.lock only supports up to 8.4)
- ✅ Composer: Installed

## 🔧 Next Steps

### 1. Install PHP 8.4 (macOS)

**Important:** The project's `composer.lock` file has dependencies that only support up to PHP 8.4. PHP 8.5+ will not work with the current lock file.

```bash
# Using Homebrew - Install PHP 8.4 (highest supported version)
brew install php@8.4

# Add PHP 8.4 to PATH (add to ~/.zshrc)
echo 'export PATH="/opt/homebrew/opt/php@8.4/bin:$PATH"' >> ~/.zshrc
echo 'export PATH="/opt/homebrew/opt/php@8.4/sbin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Verify installation (should show 8.4.x)
php --version

# If you have multiple PHP versions, you can link PHP 8.4
brew link --overwrite --force php@8.4
```

**Alternative:** If you prefer PHP 8.2 or 8.3:
```bash
brew install php@8.2  # or php@8.3
# Then update PATH accordingly
```

**Required PHP Extensions:**
- gd
- pdo_pgsql
- sodium
- curl
- intl
- mbstring
- xml
- zip
- bcmath

Install extensions if needed:
```bash
brew install php@8.2-gd
# etc.
```

### 2. Install Composer

```bash
# Download and install Composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"

# Move to global location
sudo mv composer.phar /usr/local/bin/composer

# Verify installation
composer --version
```

### 3. Start PostgreSQL

```bash
# Start PostgreSQL service (macOS with Homebrew)
brew services start postgresql@14

# Or if using different version
brew services start postgresql
```

### 4. Create Database

On macOS with Homebrew PostgreSQL, connect to the default `postgres` database:

```bash
# Connect to PostgreSQL (specify the 'postgres' database)
psql postgres

# Or explicitly with username:
psql -U nani postgres

# Create database
CREATE DATABASE hi_events;

# Exit psql
\q
```

**Note:** If `psql` without arguments tries to connect to a database named after your username and fails, always specify `postgres` as the database name when connecting.

**Note:** If you prefer to use `postgres` as the username, you can create that role:
```bash
psql
CREATE ROLE postgres WITH LOGIN PASSWORD 'postgres';
ALTER ROLE postgres CREATEDB;
\q
```

Then update `backend/.env` to use `DB_USERNAME=postgres` and `DB_PASSWORD=postgres`.

### 5. Backend Setup

```bash
cd backend

# Install PHP dependencies
composer install

# Generate application key (if not already set)
php artisan key:generate

# Run database migrations
php artisan migrate

# Create storage symbolic link
php artisan storage:link

# Start backend server
php artisan serve
```

The backend will be available at `http://localhost:8000`

### 6. Frontend Setup

```bash
cd frontend

# Install dependencies
yarn install

# Set environment variables (macOS/Linux)
export VITE_API_URL_CLIENT="http://localhost:8000/api"
export VITE_API_URL_SERVER="http://localhost:8000/api"
export VITE_FRONTEND_URL="http://localhost:5678"
export VITE_STRIPE_PUBLISHABLE_KEY="pk_test_51Ofu1CJKnXOyGeQuDPUHiZcJxZozRuERiv4vQRBtCscwTbxOL574cxUjAoNRL2YLCumgC5160pl6kvTIiAc9mOeM0058KAWQ55"

# Build and start frontend
yarn build
yarn start
```

The frontend will be available at `http://localhost:5678`

## 🚀 Quick Start Commands

Once everything is installed, you can run:

**Terminal 1 - Backend:**
```bash
cd backend
php artisan serve
```

**Terminal 2 - Frontend:**
```bash
cd frontend
export VITE_API_URL_CLIENT="http://localhost:8000/api"
export VITE_API_URL_SERVER="http://localhost:8000/api"
export VITE_FRONTEND_URL="http://localhost:5678"
yarn start
```

## 📝 Notes

- Make sure PostgreSQL is running before starting the backend
- The backend runs on port 8000
- The frontend runs on port 5678
- Environment variables need to be exported in the terminal where you run the frontend
- For production-like setup, consider using a process manager like PM2 or Supervisor

## 🔍 Troubleshooting

1. **PHP not found**: Make sure PHP is in your PATH
2. **Composer errors**: Ensure all required PHP extensions are installed
3. **Database connection errors**: Verify PostgreSQL is running and credentials are correct
4. **Frontend not connecting**: Check that environment variables are exported and backend is running
