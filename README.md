[README (1).md](https://github.com/user-attachments/files/36291974/README.1.md)
# 🍲 Food Hub

**Food Hub** is a campus food stall pre-order web app. Students create an account, browse and search the menu, add food to a cart, choose a pickup time, and place a pre-order. Stall admins manage incoming orders and the menu.

## 🌐 Live Website

👉 **https://foodhub-1-seven.vercel.app/**

## 🔑 Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | admin@foodhub.test | admin123 |
| Student | student@foodhub.test | student123 |

You can also create your own account on the Sign Up page.

## 📸 Screenshots

_Add your screenshots here._

## ✨ Features

**Authentication and roles**
- Sign up, log in, and log out with form validation
- Two roles: **admin** and **user**, each with its own navigation
- Protected pages: guests cannot open My Orders, and users cannot open Admin
- Passwords are hashed (SHA-256) before being saved

**For students (user role)**
- Search the menu by keyword and filter by stall and category
- Add items to a cart, change quantities, and remove items
- Choose a pickup time (must be at least 5 minutes ahead) and add a note
- Receive an order slip after placing an order
- Track order status (Pending, Preparing, Ready, Completed, Cancelled)
- Cancel their own pending orders, with a confirmation dialog

**For admins**
- Dashboard with KPIs: total orders, pending, preparing, revenue, menu items, users
- Search and filter all orders, then update each order's status
- Full menu CRUD: add, edit, delete, and mark items available or sold out
- Confirmation dialogs before deleting, and success or error messages

**Design**
- Responsive layout for desktop (1280px+) and mobile (375px)
- Animated hero, scrolling food strip, and card hover effects

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Design, Flexbox and Grid layout, animations, responsive styles |
| JavaScript (vanilla) | Routing, authentication, cart, orders, admin tools |
| localStorage | Browser-based data storage for this version |
| Google Fonts | Fraunces and DM Sans |
| GitHub | Version control |
| Vercel | Live deployment |

## ⚠️ Current Limitation

This version stores data in the **browser's localStorage**. That means accounts and orders exist only in the browser used to create them, so an order placed on a phone will not appear on another device's admin dashboard. A future version will replace localStorage with a **Supabase (PostgreSQL)** database, Supabase Auth, and Row Level Security.

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/christianacpac24/food-hub.git
   ```
2. Open the folder in **VS Code**.
3. Install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

## 📁 Project Structure

```
food-hub/
├── index.html   # HTML structure, CSS design, and JavaScript logic
└── README.md
```

## 🗄️ Planned Database (Supabase)

- `profiles` – user accounts and roles (admin, user)
- `stalls` – food stalls
- `menu_items` – food and drinks sold by each stall
- `orders` – pre-orders placed by users
- `order_items` – junction table linking orders and menu items (many-to-many)
- `reviews` – customer reviews of stalls

## 🤖 AI-Use Disclosure

Claude (AI assistant by Anthropic) was used to help generate the HTML, CSS, and JavaScript, and to explain the deployment steps. All code was reviewed and is understood by the author.

## 👤 Author

**Christian Acpac**
GitHub: [@christianacpac24](https://github.com/christianacpac24)
