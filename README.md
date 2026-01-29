# Blueprint Lite

Blueprint Lite is a Laravel “ServiceOps” admin dashboard demo (Customers, Jobs, Technicians).

## Goal
A clean, fast admin panel template for service businesses: intake → assignment → status tracking.

## Planned features
- Auth (login/register/password reset)
- Roles: Admin / Dispatcher / Technician
- Customers CRUD (search + filters)
- Jobs CRUD (statuses + notes + audit log)
- Technicians CRUD (assignment + workload view)
- Seeded demo data for instant evaluation

## Stack
Laravel • PHP • MySQL • Blade • Tailwind

## Local setup
```bash
composer install
copy .env.example .env
php artisan key:generate
# set DB_* in .env
php artisan migrate
php artisan serve
