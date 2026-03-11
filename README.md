# Beyond Health – Wellness E-Commerce Platform

Beyond Health is a modern **health and wellness e-commerce platform** built using **Next.js, TypeScript, and Tailwind CSS**.
The project simulates a production-ready online store with product subscriptions, blog content, and a scalable architecture for payments, authentication, and database integrations.

The goal of this project is to demonstrate **full-stack application architecture**, modern **React/Next.js development practices**, and **scalable system design** similar to real-world SaaS commerce platforms.

---

# Live Demo

Live Application:
(https://priyankapmore.github.io/index.html)

Deployment powered by **Vercel**

---

# Tech Stack

## Frontend

* **Next.js** (App Router)
* **TypeScript**
* **React**
* **Tailwind CSS**

## State Management

* React Context API

## CMS

* **Sanity**

## Payments (Planned)

* **Stripe**

## Database (Planned)

* **Supabase**

## Authentication (Planned)

* **NextAuth.js**

## Deployment

* **Vercel**

---

# Features Implemented

## Product Catalog

The platform displays a grid of health and wellness products including:

* Product images
* Descriptions
* Pricing
* Subscription options

Each product has a dedicated **product detail page**.

Users can choose:

• One-time purchase
• Monthly subscription

---

# Shopping Cart

A global cart system was built using **React Context API**.

Features include:

* Add products to cart
* Quantity management
* Subscription type tracking
* Dynamic cart state

Cart summary appears only in:

* Cart page
* Checkout page

This prevents UI clutter and follows real ecommerce UX patterns.

---

# Checkout Flow

The checkout process includes a **step-based interface**:

1. Cart Summary
2. Shipping Information
3. Delivery Method
4. Payment Step
5. Order Confirmation

When **Place Order** is clicked:

* The order is simulated
* Cart state is cleared
* User sees a success confirmation

This mocks a real ecommerce checkout workflow.

---

# Blog System

Beyond Health includes a blog section designed for:

* wellness education
* nutrition tips
* product education
* health insights

Dynamic routes allow blog pages such as:

```
/blog/benefits-of-daily-supplements
```

Blog posts are designed to be powered by **Sanity CMS**.

Example blog schema:

```javascript
export default {
  name: "post",
  type: "document",
  title: "Post",
  fields: [
    { name: "title", type: "string" },
    { name: "slug", type: "slug", options: { source: "title" } },
    { name: "content", type: "text" },
    { name: "image", type: "image" }
  ]
}
```

Example content query:

```
const posts = await client.fetch(`*[_type == "post"]`)
```

This allows blog content to be edited **without redeploying the website**.

---

# Homepage

The homepage simulates a modern **Shopify-style wellness storefront**.

It includes:

* Hero section
* Featured products
* Blog previews
* Informational section explaining the platform

Future improvements will include:

* testimonials
* newsletter signup
* featured collections

---

# Project Architecture

```
app/
  blog/
  cart/
  checkout/
  products/

components/
  ProductCard
  CheckoutSteps
  Navbar
  CartSummary

context/
  CartContext

lib/
  sanity client

sanity/
  CMS schema
```

---

# Database Integration (Planned)

The platform will integrate **Supabase** to store persistent data.

Planned database tables include:

Users
Orders
Products
Subscriptions
Order Items

Example architecture:

```
Next.js frontend
       |
Supabase API
       |
PostgreSQL database
```

This will enable:

* real order storage
* customer accounts
* order history
* subscription management

---

# Stripe Payment Integration (Planned)

Checkout will be upgraded using **Stripe**.

Features to be implemented:

* Secure card payments
* Stripe Checkout
* Payment Intents
* Webhooks for order confirmation
* Subscription billing

Example flow:

```
User Checkout
      |
Stripe Payment Intent
      |
Payment Confirmation
      |
Order stored in database
```

---

# Authentication (Future)

Authentication will be implemented using **NextAuth.js**.

Features will include:

* Customer accounts
* Secure login
* Order history
* Subscription management
* Profile management

---

# Future Improvements

The roadmap includes transforming this into a **production-grade ecommerce SaaS platform**.

Planned upgrades:

### Product System

* database driven products
* product filtering
* search functionality

### UI Enhancements

* featured product carousel
* testimonials
* customer reviews
* newsletter signup

### Performance

* SEO optimization
* image optimization
* caching strategies

### Analytics

* user analytics
* sales insights
* conversion tracking

---

# Learning Objectives

This project demonstrates:

* Modern **Next.js App Router architecture**
* **TypeScript integration in React**
* **Headless CMS integration**
* **Checkout workflow design**
* **State management with React Context**
* **Deployment pipelines**
* **Scalable SaaS architecture planning**

---

# Author

Priyanka Pratap More

Master of Engineering – Electrical & Computer Engineering
Machine Learning & Software Development Enthusiast


