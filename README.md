# Rainy Days — JavaScript 1 Course Assignment

This is my course assignment for JavaScript 1. The HTML and CSS are reused from
my first course assignment, but the hardcoded HTML has been replaced with
functions — fetching products from an API and rendering them dynamically.

## Live demo

https://oyvindfjes.github.io/JS1-Course-Assignment/

## Screenshot

![Screenshot of the Rainy Days home page](images/screenshot-home.png)

## Technologies used

- JavaScript (Vanilla)
- HTML
- CSS

## Installation and setup

```bash
git clone https://github.com/oyvindfjes/JS1-Course-Assignment.git
cd JS1-Course-Assignment
```

Open "index.html" in a browser, or run it with Live Server. No build step,
package installation or environment variables are required — the project calls
the Noroff API directly.

## Features

- Products are fetched from the Noroff API (https://docs.noroff.dev/docs/v2) and
  rendered on the Home page and the Jackets page
- Clicking a product fetches that specific product from the API and renders it
  on the "product-details" page, including additional details
- Clicking "Add to Cart" adds the selected product and size to the cart, which
  displays the added products, their quantities and total price
- Clicking "Proceed to Checkout" from the cart takes you to the "checkout" page,
  showing an order summary and asking for shipping and delivery details
- If at least a first name is provided, you are taken to the order confirmation
- Cart contents are persisted in "localStorage", so they survive a page reload

## Known issues

- Prices and totals are calculated client-side. Fine for a course assignment,
  but in a real shop the total would have to be recalculated on a server.
- The checkout flow does not process payments or send order data anywhere — it
  only leads to the confirmation page.
- The cart lives in "localStorage" only, so clearing browser storage empties it.
- Product images are loaded from the external Noroff API, so they are
  unavailable if that service is down.

## Contributing

This is a student assignment. If you find a bug or have a suggestion, feel free
to open an issue or submit a pull request.

## Author

**Øyvind Rosnes Johnsen**

- GitHub: [@oyvindfjes](https://github.com/oyvindfjes)
- Portfolio: https://oyvindfjes.github.io/portfolio/
