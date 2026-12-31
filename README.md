# 🛍️ ShopSphere

A full-featured, cross-platform **E-Commerce Marketplace** mobile application built with **Flutter** and **Firebase**, enabling users to browse and purchase products as well as list and manage their own items for sale.

## ✨ Features

* **Buy & Sell Marketplace:** Browse available products, view item details, add items to the cart, and place orders—or list and manage your own products for sale.
* **Firebase REST Authentication:** Secure user sign-up, login, and token-based session authentication via Firebase REST APIs (`http`).
* **Persistent User Sessions:** Automatically stores authentication tokens and user data locally using `shared_preferences`.
* **Reactive State Management:** Built with the `provider` package to cleanly manage products, cart items, orders, and auth state across screens.
* **Custom Typography & UI:** Styled with custom **Anton** and **Lato** fonts and modular screens/widgets.

## 🛠️ Tech Stack

* **Framework:** Flutter
* **Language:** Dart (Null-Safety enabled)
* **Backend & Auth:** Firebase Realtime Database & Firebase REST Auth API (`http`)
* **State Management:** Provider (`provider: ^6.0.1`)
* **Local Persistence:** `shared_preferences`
* **Formatting & Utilities:** `intl`

## 📂 Project Structure

```text
lib/
├── models/                         # Data models for Products, Cart, Orders, and HTTP exceptions
├── providers/                      # State management & Firebase REST API logic (Auth, Products, Cart, Orders)
├── screens/                        # App screens (Auth, Products Overview, Detail, Cart, Orders, User Products, Edit Product)
├── widgets/                        # Reusable UI components (ProductItem, CartItem, OrderItem, AppDrawer)
├── generated_plugin_registrant.dart
└── main.dart                       # App entry point, MultiProvider setup, and theme configuration
```

## 🚀 Getting Started

1. **Prerequisites:**
   * Flutter SDK installed on your machine
   * A Firebase project with **Realtime Database** and **Email/Password Authentication** enabled

2. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```

3. **Navigate to the project directory:**
   ```bash
   cd ShopSphere
   ```

4. **Install dependencies:**
   ```bash
   flutter pub get
   ```

5. **Configure Firebase:**
   * Add your Firebase Web API key and Realtime Database URL inside the `providers/` configuration files.

6. **Run the app:**
   ```bash
   flutter run
   ```
