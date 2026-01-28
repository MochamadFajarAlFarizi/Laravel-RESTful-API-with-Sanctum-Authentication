<h1 align="center">Laravel RESTful API with Sanctum Authentication</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-11-ff2d20?style=for-the-badge&logo=laravel" alt="Laravel 11">
  <img src="https://img.shields.io/badge/PHP-8.2-777bb4?style=for-the-badge&logo=php" alt="PHP 8.2">
  <img src="https://img.shields.io/badge/MySQL-Database-4479a1?style=for-the-badge&logo=mysql" alt="MySQL">
</p>

<p align="center">
  <strong>A robust Backend API for Content Management featuring Secure Token-based Authentication.</strong>
</p>

---

## 📌 Project Overview
This project is a standard **RESTful API** built with **Laravel 11**. It implements secure authentication using **Laravel Sanctum**. Users are required to register and login to receive a <b>Bearer Token</b>, which grants access to protected CRUD operations for Categories and Posts.

## 🚀 Key Features
- [x] **Secure Authentication**: Register and Login functionality generating plain-text tokens.
- [x] **Middleware Protection**: Restricted access ensures data safety.
- [x] **Categories CRUD**: Full management of data categories.
- [x] **Posts CRUD**: Manage posts with established <i>One-to-Many</i> relationships.
- [x] **Database Integrity**: Automated cascade deletes to keep data clean.

---

## 🛠️ API Endpoints

### 🔐 Authentication
| Method | Endpoint | Description |
|---|---|---|
| <kbd>POST</kbd> | `/api/register` | Create a new user account |
| <kbd>POST</kbd> | `/api/login` | Authenticate and get token |

### 📂 Categories (Protected)
| Method | Endpoint | Description |
|---|---|---|
| <kbd>GET</kbd> | `/api/categories` | Fetch all categories |
| <kbd>POST</kbd> | `/api/categories` | Create a new category |
| <kbd>PUT</kbd> | `/api/categories/{id}` | Update category details |
| <kbd>DELETE</kbd> | `/api/categories/{id}` | Remove a category |

### 📝 Posts (Protected)
| Method | Endpoint | Description |
|---|---|---|
| <kbd>GET</kbd> | `/api/posts` | Fetch posts with category data |
| <kbd>POST</kbd> | `/api/posts` | Create a new post |
| <kbd>PUT</kbd> | `/api/posts/{id}` | Update post content |
| <kbd>DELETE</kbd> | `/api/posts/{id}` | Delete a specific post |

---

## ⚙️ Installation Guide

Follow these steps to set up the project locally:

1. **Clone the Repository**
<pre><code>git clone https://github.com/your-username/your-project-name.git</code></pre>

2. **Install Composer Dependencies**
<pre><code>composer install</code></pre>

3. **Environment Configuration**
<p>Copy <code>.env.example</code> to <code>.env</code> and configure your database credentials:</p>
<pre><code>cp .env.example .env</code></pre>

4. **Generate Key & Run Migrations**
<pre><code>php artisan key:generate
php artisan migrate</code></pre>

5. **Start the Local Server**
<pre><code>php artisan serve</code></pre>

---

## 🧪 API Testing
<p>Testing is best performed via <b>Postman</b>. Ensure the following configuration:</p>

1. Set <code>Accept: application/json</code> in the **Headers**.
2. Perform a Login request to receive your <b>Bearer Token</b>.
3. Apply the token in the **Authorization** tab to access protected routes.

<p align="center">
  <img src="https://assets.postman.com/postman-docs/bearer-token-auth.png" width="500" alt="Postman Bearer Token Preview">
</p>

<p align="right">(<a href="#top">back to top</a>)</p>
