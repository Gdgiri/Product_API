# Product API Integration Guide

Welcome to the **Product API**! This guide will help you integrate our product data into your own website seamlessly. This API allows you to fetch product details and list them on your platform, where you can then handle your own booking logic.

---

## 🚀 Getting Started

To use this API, you will need the base URL of the service. 

### Base URL
`http://localhost:8000` (Update this to the production URL when deployed)

---

## 🛠 API Endpoints

### 1. Fetch All Products
Retrieve a list of all available products.

- **URL:** `/api/products`
- **Method:** `GET`
- **Response:** `200 OK`
- **Example Response:**
```json
[
  {
    "_id": "643...123",
    "productName": "Awesome Gadget",
    "description": "A must-have gadget for tech lovers.",
    "amt": 99.99,
    "imageUrl": "https://example.com/image.jpg",
    "createdAt": "2023-04-01T10:00:00Z",
    "updatedAt": "2023-04-01T10:00:00Z"
  }
]
```

### 2. Fetch Single Product
Retrieve detailed information for a specific product using its ID.

- **URL:** `/api/products/:id`
- **Method:** `GET`
- **Response:** `200 OK` or `404 Not Found`

---

## 💻 Frontend Integration Example

Here is how you can fetch and display these products on your website using Vanilla JavaScript.

### HTML Structure
```html
<div id="product-list" class="grid-container"></div>
```

### JavaScript Implementation
```javascript
async function loadProducts() {
    const apiUrl = 'http://localhost:8000/api/products';
    
    try {
        const response = await fetch(apiUrl);
        const products = await response.json();
        
        const container = document.getElementById('product-list');
        container.innerHTML = products.map(product => `
            <div class="product-card">
                <img src="${product.imageUrl}" alt="${product.productName}" />
                <h3>${product.productName}</h3>
                <p>${product.description}</p>
                <div class="price">$${product.amt}</div>
                <button onclick="handleBooking('${product._id}')">Book Now</button>
            </div>
        `).join('');
    } catch (error) {
        console.error('Error fetching products:', error);
    }
}

function handleBooking(productId) {
    // You can handle your own booking logic here
    // For example, redirecting to a checkout page on your site
    alert('Proceeding to book product ID: ' + productId);
}

loadProducts();
```

---

## 🗄 Storing API Configuration

For developers who want to manage multiple APIs or dynamic endpoints, we recommend storing the API configuration in your local database.

### Recommended Database Schema (SQL Example)
```sql
CREATE TABLE external_apis (
    id INT PRIMARY KEY AUTO_INCREMENT,
    api_name VARCHAR(255) NOT NULL,
    base_url VARCHAR(255) NOT NULL,
    api_key VARCHAR(255), -- If authentication is added later
    is_active BOOLEAN DEFAULT TRUE
);
```

### Why store it in a DB?
- **Easy Updates**: Change the API URL in one place without redeploying code.
- **Multi-Tenant**: Support different product sources for different segments of your site.
- **Toggle Features**: Easily enable or disable the product listing from your admin panel.

---

## 🔐 Security Note
Currently, this API is public. We recommend that in production, you use HTTPS and potentially add an `API Key` in the request headers for added security.

---

*Need help? Contact the API development team.*
