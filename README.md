# Snack Shop — E-Commerce Website

An online snack shop built with PHP and MySQL — a complete storefront for customers plus an admin dashboard for the shop owner.

This was the final project of the Web Design & Development (Fullstack) course at YHA Computer Training Center (February 2026).

## Features

- **Product browsing** — products with categories and best-selling items.
- **Favourites, cart and checkout flow** — save favourite snacks, add to cart and check out.
- **User accounts** — registration and login, plus product reviews.
- **Contact page** — customer messages delivered to the admin.
- **Admin dashboard** — manage products, categories, orders and customer messages, and track balance / sales.

## Tech Stack

- **PHP** (plain PHP, no framework) + **MySQL** (database `anyarthar`, via `db.php`)
- **HTML / CSS / JavaScript** — Bootstrap 5 and Font Awesome
- **ERD and Figma** — database design and UI design in `ERD and Figma/`

## Project Structure

```text
project/
├── index.php            # home page
├── product.php          # product browsing
├── cart.php             # shopping cart
├── favsnack.php         # favourites
├── login.php / register.php
├── review.php           # product reviews
├── contact.php          # contact messages
├── db.php               # MySQL connection
├── admin/               # admin dashboard (products, orders, balance)
├── projectphoto/        # product photos
└── ERD and Figma/       # database ERD and UI design
```

## Run Locally

```bash
git clone https://github.com/aungKphyo/project.git
```

1. Put the folder in your PHP server's web root (e.g. XAMPP `htdocs/`).
2. Create a MySQL database named `anyarthar`.
3. Update the MySQL credentials in `db.php` to match your local setup.
4. Start Apache and MySQL, then open http://localhost/snack-shop

## Author

**Aung Khant Phyo** — Computer Science applicant, Fall 2027

- Portfolio: https://aungKphyo.github.io
- GitHub: https://github.com/aungKphyo
