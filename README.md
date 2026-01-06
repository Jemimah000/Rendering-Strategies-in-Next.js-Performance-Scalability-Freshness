# Rendering Strategies in Next.js: Static, Dynamic & Hybrid

## Overview

In a Next.js App Router application, choosing between **static**, **dynamic**, and **hybrid rendering** directly affects:

- **Performance (speed)**
- **Scalability (server load & cost)**
- **Data freshness**

Each rendering strategy optimizes two of these well, but compromises the third.  
The key is to choose the **right strategy for the right page**.

---
---

## 1. Static Rendering (SSG)

### What it is
Pages are generated at **build time** and served from a **CDN**.

### Characteristics
- Very fast page loads
- Highly scalable
- Low server cost
- Data can become outdated

### When to use
- Landing pages
- Product catalogs
- Content that rarely changes

### Example Usage
```js
export const dynamic = "force-static";

fetch("/api/products", {
  cache: "force-cache"
});
```
---

## 2.Dynamic Rendering (SSR)

### What it is

Pages are rendered on every request.

### Characteristics

- **Always fresh data**

- **Slower than static**

- **Higher server cost**

- **Less scalable**

### When to use

- **User dashboards**

- **Personalized pages**

- **Authentication-based content**

### Example Usage
```js
export const dynamic = "force-dynamic";

fetch("/api/user", {
  cache: "no-store"
});
```

This guarantees the user always sees real-time data.

---
## 3. Hybrid Rendering (ISR)

### What it is
A mix of **static** and **dynamic rendering** using **Incremental Static Regeneration (ISR)**.

### Characteristics
- **Fast initial load**
- **Periodically refreshed data**
- **Balanced server usage**

### When to use
- **News feeds**
- **Blogs**
- **Frequently updated but not real-time content**

### Example Usage
```js
export const revalidate = 60;

fetch("/api/news", {
  next: { revalidate: 60 }
});

