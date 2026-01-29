# How to update product images

To update your product images, you need to modify the `server/storage.ts` file where the initial product data is defined.

### 1. Locate the `seedProducts` function
Open `server/storage.ts` and find the `seedProducts` function (around line 53).

### 2. Update the `imageUrl` property
Currently, the products are created without a specific `imageUrl` property in the seed data array. You can add it to each product object.

**Change this section:**
```typescript
const seedData = [
  // Flours
  { name: "Wheat Chakki Flour", category: "Flours", type: "solid", priceRetail: 120, priceWholesale: 110 },
  // ...
];
```

**To this:**
```typescript
const seedData = [
  // Flours
  { 
    name: "Wheat Chakki Flour", 
    category: "Flours", 
    type: "solid", 
    priceRetail: 120, 
    priceWholesale: 110,
    imageUrl: "https://your-image-url.com/wheat.jpg" // Add your URL here
  },
  // ...
];
```

### 3. Reset the database
After updating the code, you need to clear the products table so it can re-seed with the new images. You can do this by running this command in the shell:
`psql $DATABASE_URL -c "TRUNCATE products CASCADE;"`

Then restart the application.

### Alternative: Using an Admin Dashboard
If you want to update images frequently, we can build a simple admin page to upload/update product details directly through the website. Let me know if you'd like that!
