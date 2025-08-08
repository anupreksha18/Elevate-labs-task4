# Task 4 – Make a Website Mobile-Friendly Using CSS Media Queries

## 📌 Objective
Convert an existing desktop-only HTML page into a **mobile-friendly responsive design** using CSS media queries.

## 🛠 Tools Used
- HTML5
- CSS3
- Font Awesome (icons)
- Chrome DevTools
- VS Code

## 📱 Implementation Steps
1. Added **viewport meta tag** for proper scaling on mobile.
2. Identified fixed-width elements and replaced with **percentage widths**.
3. Created **CSS media queries** for:
   - **Max-width: 700px** → Show hamburger menu, stack nav links vertically, change grid to 2 columns.
   - **Max-width: 500px** → Stack all content in 1 column.
4. Made images responsive using:
   ```css
   img {
       max-width: 100%;
       height: auto;
   }

Tested responsiveness using Chrome DevTools (mobile device toolbar).

📂 Deliverables
index.html – Base structure of Microsoft homepage clone.

style.css – Contains responsive design and media queries.

images/ – Logo, showcase, cards, and icons.

✅ Result
The page now adapts smoothly to:

Desktop view (multi-column layout)

Tablet view (2-column cards, vertical nav)

Mobile view (single-column layout, collapsible menu)