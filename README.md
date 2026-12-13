# Mecca Online — Vendors and Services Dashboard

Admin dashboard for an online services marketplace: vendors, their categories and services, plus hotels, hotel details and orders. Built with Laravel 12, Blade and Laravel Breeze.

## Features

- Authentication with Laravel Breeze.
- Dashboard counters: total and active vendors, total vendor services, total categories, and the latest vendors.
- Vendors: list, create, show and edit, each linked to a category.
- Categories and vendor services.
- Sections and section media per vendor.
- Hotels, hotel details and item types.
- Orders: create, update, delete and change order status.
- Users: create, update, delete.

## Tech stack

- PHP 8.2+, Laravel 12
- Blade views, Laravel Breeze
- MySQL (see `.env.example`)
- Vite + Tailwind CSS
- Toast notifications (`devrabiul/laravel-toaster-magic`, `php-flasher/flasher-laravel`)

## Main models

`Vendor`, `VendorService`, `VendorSlide`, `Category`, `Section`, `SectionMedia`, `Hotel`, `HotelDetail`, `HotelUser`, `ItemType`, `Order`, `User`

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env
php artisan migrate
npm install
npm run build
php artisan serve
```

Or run `composer setup` and then `composer dev` to start the Laravel and Vite dev servers together.
