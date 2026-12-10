# Petzania – Pet Care Platform Administration (Backend)

Backend and administration dashboard for **Petzania**, a pet care platform. The project is built with **Laravel 10** using a **modular architecture** (nwidart/laravel-modules), with role-based access control for the team managing the platform's services, stores, products and app content.

> Developed during my backend internship at **PROJECX** (August – October 2023), where I worked on the platform's backend, APIs and administration dashboard in a collaborative team.

---

## Highlights

- **Modular architecture**: pet-care features live in a self-contained `Petcare` module, separated from the core application.
- **Role-based access control** with Spatie Laravel Permission (roles and users management).
- **Administration dashboard** for managing the platform's catalogue and configuration.
- **API-ready authentication** with Laravel Sanctum.

---

## Features

### Core application
- Authentication (Laravel UI)
- Dashboard home
- **Users** management (full CRUD)
- **Roles & permissions** management (full CRUD)
- **Products** management (full CRUD)

### `Petcare` module
- **Services**: manage the pet care services offered on the platform (full CRUD)
- **Stores**: manage partner stores (create, edit, update, delete)
- **App settings**: manage application content and configuration entries
- **General settings**: platform-wide settings page

All module routes are protected by authentication.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8.1, Laravel 10 |
| Architecture | nwidart/laravel-modules (modular monolith) |
| Authorization | Spatie Laravel Permission |
| Authentication | Laravel UI, Laravel Sanctum |
| Forms & views | Blade, Laravel Collective HTML |
| Database | MySQL |
| Dev tools | Laravel Debugbar, Laravel Pint, PHPUnit |

---

## Project Structure (overview)

```
app/Http/Controllers           Core: Home, Users, Roles, Products
Modules/Petcare                Pet care module
  ├── Http/Controllers         Services, Stores, Settings, App settings
  └── Routes                   Module web and API routes
modules_statuses.json          Enabled modules
```

---

## Getting Started

```bash
git clone https://github.com/omarmusallam/petzania-main.git
cd petzania-main
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

---

## Author

**Omar Abo Musallam**, Laravel Backend Developer, Gaza, Palestine
GitHub: [@omarmusallam](https://github.com/omarmusallam) · LinkedIn: [omar-musallam](https://www.linkedin.com/in/omar-musallam/)
