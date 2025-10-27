# 🏪 Multi-Tenant eCommerce Platform (Laravel 11 + Vue 3)

## 📖 Overview

**Multi-Tenant eCommerce** is a full-stack eCommerce platform built with **Laravel 11** and **Vue 3 (Inertia.js)**, featuring a **multi-tenant, multi-database** architecture powered by the [`stancl/tenancy`](https://tenancyforlaravel.com) package.

Each tenant represents an independent store with its own database, ensuring strict data isolation and scalability.  
The **central application** acts as the global portal for managing tenants, authenticating users, and handling cross-tenant operations such as registration and access control.

---

## 🧩 System Architecture

```

Central Database (Portal)
│
├── users (buyers)
├── tenants (tenant metadata)
└── domains (tenant domains)

Tenant Database (Store)
│
├── users (sellers)
├── products
├── carts
├── cart_items
└── orders

````

- **Central app** → handles authentication, tenant registration, and buyer accounts.  
- **Tenant app** → isolated environment for each store (products, orders, sellers).  

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Backend** | Laravel 11, PHP 8.3 |
| **Frontend** | Vue 3 + Inertia.js + Vite |
| **Database** | PostgreSQL (Central & Tenant DBs) |
| **Authentication** | Laravel Breeze |
| **Multi-Tenancy** | stancl/tenancy |
| **ORM** | Eloquent |
| **UI** | TailwindCSS |
| **Deployment** | Localhost / Docker-ready |

---

## 🚀 Features

### 🏠 Central Application
- Buyer registration & authentication (Laravel Breeze)
- Tenant creation & domain management
- Stores directory and tenant metadata

### 🏬 Tenant Application
- Seller dashboard per tenant
- Product CRUD (Create, Read, Update, Delete)
- Shopping cart & checkout per tenant
- Data isolation across tenants
- Role-based access control (optional: `spatie/laravel-permission`)

---

## 🛠️ Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Raihanarrasyid/multitenant.git
cd multitenant
````

### 2️⃣ Install Dependencies

```bash
composer install
npm install
npm run dev
```

### 3️⃣ Setup Environment

Duplicate `.env.example` → `.env`, and update:

```env
APP_NAME="Multitenant ECommerce"
APP_ENV=local
APP_DEBUG=true

DB_CONNECTION=pgsql
DB_DATABASE=central_db
DB_USERNAME=postgres
DB_PASSWORD=yourpassword
```

### 4️⃣ Run Migrations

```bash
php artisan migrate
php artisan tenancy:install
```

### 5️⃣ Create a Tenant

```bash
php artisan tenant:create
```

Then register a domain for the tenant:

```php
$tenant->domains()->create(['domain' => 'store1.localhost']);
```

### 6️⃣ Run the Application

```bash
php artisan serve
```

Now visit:

* `http://localhost` → Central app
* `http://store1.localhost` → Tenant store

---

## 🧮 Database Design

| Table        | Description                         | Location         |
| ------------ | ----------------------------------- | ---------------- |
| `users`      | Buyers (central) / Sellers (tenant) | Central / Tenant |
| `tenants`    | Tenant metadata                     | Central          |
| `domains`    | Tenant domain list                  | Central          |
| `products`   | Store products                      | Tenant           |
| `carts`      | Shopping cart per buyer             | Tenant           |
| `cart_items` | Items inside the cart               | Tenant           |
| `orders`     | Checkout transactions               | Tenant           |
| `users`      | Sellers                             | Tenant           |

---

## 🧠 Concept: Multi-Database Isolation

Each tenant owns its own database schema.
This means:

* Complete data separation between tenants.
* Safer scaling and database backup strategy.
* Cross-tenant queries are **not allowed**.

Central and tenant connections are handled automatically by the tenancy middleware:

```php
Route::middleware([
    'web',
    InitializeTenancyByDomain::class,
    PreventAccessFromCentralDomains::class,
])->group(function () {
    
});
```

---

## 🧪 Testing

Run all migrations and seeders before testing:

```bash
php artisan migrate:fresh --seed
php artisan test
```

## 🧰 Folder Structure

```
app/
├── Models/
│   ├── Tenant.php
│   ├── Product.php
│   ├── Cart.php
│   └── CartItem.php
├── Http/
│   ├── Controllers/
│   └── Middleware/
database/
├── migrations/
│   └── tenant
```

## 📚 References

* [Laravel 11 Documentation](https://laravel.com/docs)
* [Vue 3 + Inertia.js Guide](https://inertiajs.com)
* [stancl/tenancy Package](https://tenancyforlaravel.com/docs/v4)
* [Laravel Breeze](https://laravel.com/docs/starter-kits#breeze)

## 📝 License

This project is open-source and licensed under the [MIT License](LICENSE).

