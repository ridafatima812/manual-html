# Survey Form Project

## Project Overview
This project is a simple **Survey Form** created using only pure HTML.  
The purpose of this project is to practice basic HTML form elements and table structure without using CSS.

The form collects:
- Name
- Email
- Age
- Current Role
- Recommendation Feedback
- Favorite Feature
- Improvement Suggestions



---

# index.html

This file contains the complete survey form code.

The form is built using:
- `<form>`
- `<table>`
- `<input>`
- `<select>`
- `<option>`
- `<radio>`
- `<checkbox>`

---

# HTML Elements Explanation

## 1. Form Tag

```html
<form>
</form>
```

### Purpose
The `<form>` tag is used to create the survey form container.

---

# 2. Table Tag

```html
<table cellpadding="8">
</table>
```

### Purpose
The table is used to align labels and input fields in rows and columns.

### Decision
A table layout was used because it keeps the form organized and easy to read.

---

# 3. Table Row `<tr>`

```html
<tr>
</tr>
```

### Purpose
Defines each row inside the table.

---

# 4. Table Data `<td>`

```html
<td></td>
```

### Purpose
Used for labels and form fields inside table rows.

---

# 5. Text Input Field

```html
<input type="text" placeholder="Enter your name">
```

### Purpose
Allows the user to enter their name.

---

# 6. Email Input Field

```html
<input type="email" placeholder="Enter your email">
```

### Purpose
Accepts email format input.

---

# 7. Number Input Field

```html
<input type="number" placeholder="Age">
```

### Purpose
Allows only numeric values.

---

# 8. Dropdown Menu

```html
<select>
    <option>Student</option>
</select>
```

### Purpose
Allows users to select their current role.

---

# 9. Radio Buttons

```html
<input type="radio" name="recommend">
```

### Purpose
Allows users to select only one option.

### Why `name="recommend"`?
Because radio buttons with the same name belong to one group.

---

# 10. Checkboxes

```html
<input type="checkbox">
```

### Purpose
Allows users to select multiple options.

---

# Form Sections

## User Information Section
This section collects:
- Name
- Email
- Age

---

## Role Selection Section
Users choose their current role using a dropdown menu.

---

## Recommendation Section
Users select how likely they are to recommend freeCodeCamp.

Options:
- Definitely
- Maybe
- Not Sure

---

## Favorite Feature Section
Users select what they like most in FCC.

---

## Improvement Suggestions Section
Users can select multiple improvements using checkboxes.

---



## Why Table Layout?
Table layout helps:
- Keep labels aligned
- Create clean spacing
- Make the form easy to understand

---

# Technologies Used

- HTML5

---

# Learning Outcomes

After completing this project, I learned:
- How to create forms in HTML
- How to use tables for layout
- How to create dropdown menus
- How radio buttons work
- How checkboxes work
- How different input types work

---

# Timeless Watches – HTML Product Page Project

## Project Overview
This project is a **static product landing page** built using only pure HTML.  
It represents a simple e-commerce style layout for a luxury watch brand called **“Timeless Watches”**.

The goal of this project is to practice:
- HTML tables for layout
- Image handling
- Basic UI structuring without CSS
- Product page design logic
- Nested tables usage



---

# index.html

This file contains the full product page layout.

It includes:
- Navigation bar
- Product image section
- Image gallery
- Product details section
- Price display
- Rating section
- Quantity selector (static)
- Add to cart button (static UI)
- Promotional offer section

---

# Page Layout Breakdown

## 1. Main Container Table

```html
<table align="center" border="3" width="750">
```

### Purpose:
- Centers the whole page
- Creates a fixed layout container
- Gives border for visible structure

---

## 2. Navigation Bar

```html
<tr bgcolor="#1f2a44">
```

### Contains:
- Brand name: TIMELESS WATCHES
- Search bar
- Navigation links (Shop, Brands, Contact, etc.)

### Design Decision:
- Used a nested table to align items horizontally
- Dark background for contrast

---

## 3. Search Input

```html
<input type="text" value="Search..." size="30">
```

### Purpose:
Allows users to simulate product search (UI only).

---

## 4. Product Section Layout

```html
<table width="100%" cellpadding="10">
```

### Structure:
Split into two main columns:
- Left → Product Images
- Right → Product Details

---

# Left Section – Product Images

## Main Image

```html
<img src="..." width="280" height="300">
```

### Purpose:
Displays the main product image.

---

## Thumbnail Gallery

```html
<img src="..." width="40" height="40">
```

### Purpose:
- Shows multiple product variations
- Acts like a mini gallery (UI only)

---

# Right Section – Product Details

## Product Title

```html
<b>Elegant Luxury Watch</b>
```

### Purpose:
Displays product name in bold.

---

## Brand Name

```html
PREMIUM TIME CO
```

### Purpose:
Shows product brand.

---

## Price Section

```html
<b>$499.99</b>
<strike>$799.99</strike>
<b>38% OFF</b>
```

### Purpose:
- Shows discounted pricing
- Strike tag indicates old price

---

## Product Description

Explains:
- Luxury design
- Premium material
- Suitable for formal use

---

## Rating Section

```html
★★★★★
Rated 4.8/5 (892 reviews)
```

### Purpose:
Displays user trust and reviews (static UI).

---

# Quantity Selector (UI Only)

```html
<table border="1">
<tr>
<td>-</td>
<td>1</td>
<td>+</td>
</tr>
</table>
```

### Purpose:
- Simulates quantity control
- Not functional (HTML only)

---

# Add to Cart Button

```html
<table width="250" bgcolor="#1f2a44">
```

### Purpose:
Acts as a styled button using table.

Text:
- “Add to Bag”

---

# Promotional Section

## Limited-Time Offer

```html
<b>Limited-Time Offer!</b>
```

### Purpose:
Creates urgency for user engagement.

---

## Newsletter Signup CTA

```html
Sign Up Now
```

### Purpose:
Encourages users to subscribe (UI only).

---

# Design Decisions

## Why Tables Were Used?
- Easy alignment for beginners
- Helps create structured layout without CSS
- Works well for grid-like product pages

---



## Why Nested Tables?
Nested tables were used to:
- Separate navbar, product section, and details
- Keep layout organized
- Control alignment precisely

---

# Features Implemented

- Product image display
- Thumbnail gallery
- Price comparison
- Rating display
- Navigation bar
- Search input UI
- Call-to-action button (Add to Bag)
- Promotional offer section

---

# Technologies Used

- HTML5 only

---

# Learning Outcomes

After completing this project, I learned:
- How to build page layouts using tables
- How to structure product pages
- How to use images effectively in HTML
- How nested tables work
- How e-commerce UI is structured

---

# manual-html

##  Demo Video

[Watch Demo Video](https://youtu.be/ohAXCS5yMxE?si=7Q58L2Wb7zU5XQE9)



---
