# 🛍️ E-commerce Web App — React + Redux

A simple e-commerce web app built with **React (Vite)** and **Redux**. The UI was converted from a **Figma design** into reusable React components.

🔗 **Live Demo:** [ecommerce-in-react-redux.vercel.app](https://ecommerce-in-react-redux.vercel.app)

---

## ✨ Features

- 🛒 Product listing
- 📄 Product detail page
- ➕ Add to cart / ❌ Remove from cart
- ❤️ Wishlist
- 🔐 Sign-in and Sign-up pages
- 🪟 Modal popups
- 🖼️ Image slider using Swiper.js
- 🚫 Custom error page

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Frontend | React, Vite |
| State management | Redux (cart and wishlist slices, central store) |
| Slider | Swiper.js |
| Deployment | Vercel |

## 📁 Project Structure

```
src/
├── assets/
├── components/
│   ├── Navbar.jsx
│   ├── Card.jsx
│   ├── Detail.jsx
│   ├── Cart.jsx
│   ├── Wish.jsx
│   ├── Modal.jsx
│   ├── SwiperJs.jsx
│   ├── Signin.jsx
│   ├── Signup.jsx
│   ├── Error.jsx
│   ├── Footer.jsx
│   ├── FooterUpper.jsx
│   ├── Store.js
│   ├── cartSlice.js
│   └── wishSlice.js
└── App.css
```

## 🚀 Run Locally

```bash
# Clone the repository
git clone https://github.com/RahulKGEC/Ecommerce_In_React_Redux.git

# Go to the project folder
cd Ecommerce_In_React_Redux

# Install dependencies
npm install

# Start the development server
npm run dev
```

Then open the local URL shown in the terminal (usually `http://localhost:5173`).

## 👤 Author

**Rahul Shaw**
- GitHub: [RahulKGEC](https://github.com/RahulKGEC)
- LinkedIn: [rahul-shaw-97142937a](https://www.linkedin.com/in/rahul-shaw-97142937a/)
