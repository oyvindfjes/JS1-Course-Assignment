# Project Title

This is my course assignment for JavaScript 1. The HTML/CSS is from my first course assignment. This project uses the original design and replaces hard coded HTML with functions, for instance fetching the products from an API and rendering them.

## Features

- Products are fetched from API https://docs.noroff.dev/docs/v2 and rendered on the Home page and Jackets page
- When clicking a product, the specific profuct is fetched from the API and rendered on the "product-details" page including some more details
- Clicking "Add to cart" will add the selected product to the cart, which displays the added products, their quantity and total price.
- Clcicking "Proceed to Checkout" from the cart will take you to the "checkout" page, showing you an order summary and asking for the shipping and delivery details.
- If at least a first name is provided, it will take you to the order confirmation.

## Prerequisites

## Getting Started

### Installation

```bash
npm install
```

### Running the project

```bash
npm run dev
```

### Running tests

```bash
npm run test
```

## Environment Variables

Create a `.env` file in the root directory:

```bash
API_KEY=your-api-key-here
BASE_URL=https://example.com/api
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run test` - Run tests
- `npm run lint` - Run ESLint

## Technologies

- JavaScript
- HTML
- CSS

## Author

oyvindfjes
