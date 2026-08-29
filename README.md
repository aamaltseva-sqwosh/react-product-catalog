# Nice Gadgets

Nice Gadgets is a responsive e-commerce product catalog built with React and TypeScript.

The application allows users to browse products by category, search and sort products, view detailed product information, add items to favorites and cart, and manage product quantities.

## Live Preview

[Nice Gadgets – Live Demo](https://aamaltseva-sqwosh.github.io/react-product-catalog/)

## Design Reference

[Phone catalog (V2) Original Dark – Figma](https://www.figma.com/design/WMdJ24eHk4EkSr25mrt7Y2/Phone-catalog--V2--Original-Dark?node-id=0-1&p=f&t=Ugb1v3NatZK8RPAe-0)
## Technologies Used

- React
- TypeScript
- React Router
- SCSS
- CSS Modules
- Vite
- Local Storage
- REST API / JSON data
- Git & GitHub

## Features

- Responsive design for mobile, tablet, and desktop
- Product categories: phones, tablets, and accessories
- Product search with debounce
- Product sorting by newest, name, and price
- Pagination with configurable items per page
- Product details page
- Product image gallery
- Product color and capacity selection
- Suggested products
- Favorites
- Shopping cart
- Product quantity management
- Cart total calculation
- Persistent cart and favorites using Local Storage
- URL-based search, sorting, and pagination parameters
- Loading, error, and empty states
- Mobile navigation
- Responsive product sliders
- Automatic banner slider

## Challenges

During the development of Nice Gadgets, several challenges required additional attention:

- **State management** — implementing cart and favorites functionality while keeping the state synchronized across different pages and persisting data in Local Storage.
- **URL synchronization** — keeping search, sorting, pagination, and items-per-page settings synchronized with URL query parameters.
- **Product variations** — handling different product colors and capacities and navigating between the corresponding product versions.
- **Responsive layout** — adapting the catalog, product details, sliders, navigation, and cart for mobile, tablet, and desktop screens.
- **Product sliders** — implementing responsive horizontal sliders with navigation controls and correct scroll behavior.
- **Search and filtering** — implementing debounced search together with sorting and pagination without unnecessary updates.
- **Reusable components** — creating reusable product cards, grids, sliders, pagination, and navigation components while keeping the application structure maintainable.

## Getting Started

To run the project locally:

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd react_phone-catalog
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

## Available Scripts

Run the development server:

```bash
npm start
```

Run lint checks:

```bash
npm run lint
```

Create a production build:

```bash
npm run build
```

Run tests:

```bash
npm test
```

## Project Structure

```text
src/
├── api/
├── assets/
├── components/
├── context/
├── pages/
├── styles/
├── types/
└── utils/
```

## Author

Anna Maltseva
