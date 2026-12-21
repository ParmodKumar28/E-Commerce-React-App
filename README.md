# 🛍️ React E-Commerce App

A simple online store built with **React**, **Redux Toolkit** and **Firebase Firestore**. Browse products, sort them by price, add your own, and manage a shopping cart that is saved in the cloud.

> Built as a skill test at Coding Ninjas while learning React.

![Home page](docs/screenshots/home.png)

## ✨ Features

- **Browse products** with pagination (5 per page) and **sort by price**
- **Add, edit and delete** products
- **Product details page** with image gallery, rating, price and quantity selector
- **Shopping cart** saved in Firestore: add, remove, increase and decrease quantity
- Live **cart item count** in the navbar
- **Toast notifications** for every success and error
- **Responsive** layout for phones, tablets and large screens

## 📸 Screenshots

| Product page | Cart |
| :---: | :---: |
| ![Product page](docs/screenshots/product-page.png) | ![Cart](docs/screenshots/cart.png) |

| Add product | Mobile |
| :---: | :---: |
| ![Add product](docs/screenshots/add-product.png) | <img src="docs/screenshots/mobile.png" width="260" alt="Mobile view" /> |

## 🛠️ Tech Stack

| Area | Tools |
| --- | --- |
| UI | React 18, CSS Modules |
| Routing | React Router |
| State | Redux Toolkit |
| Cart storage | Firebase Firestore |
| Product data | [DummyJSON](https://dummyjson.com) API |
| Extras | React Toastify, React Spinners, React Rating Stars |

## 🚀 Getting Started

**1. Clone and install**

```bash
git clone https://github.com/ParmodKumar28/E-Commerce-React-App.git
cd E-Commerce-React-App
npm install
```

**2. Add your Firebase config**

Create a Firebase project with a Firestore database, then copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

```env
REACT_APP_API_KEY=
REACT_APP_AUTH_DOMAIN=
REACT_APP_PROJECT_ID=
REACT_APP_STORAGE_BUCKET=
REACT_APP_MESSAGING_SENDER_ID=
REACT_APP_APP_ID=
```

`.env` is git-ignored, so your keys stay private.

**3. Run the app**

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## 🔒 Firestore Rules

The app only uses a `cart` collection and has no login, so these rules allow just that:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /cart/{itemId} {
      allow read, delete: if true;
      allow create: if request.resource.data.keys().hasOnly(['product', 'qty'])
                    && request.resource.data.qty is int
                    && request.resource.data.qty >= 1
                    && request.resource.data.qty <= 100
                    && request.resource.data.product is map;
      allow update: if request.resource.data.diff(resource.data).affectedKeys().hasOnly(['qty'])
                    && request.resource.data.qty is int
                    && request.resource.data.qty >= 1
                    && request.resource.data.qty <= 100;
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

## 📁 Project Structure

```
src/
├── Components/   Navbar, Form, Product Card, Products List, Cart Item
├── Pages/        HomePage, ProductPage, CartPage, 404
├── Redux/        Store and reducers (products, cart)
└── Config.js/    Firebase setup
```

## 🎥 Demo Video

https://github.com/ParmodKumar28/E-Commerce-React-App/assets/91540271/40c043b5-7d8e-4f41-88a4-dc20620da6ca

## 🤝 Contributing

Contributions are welcome! Open an issue or submit a pull request to improve the project.
