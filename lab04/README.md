# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Sirawuth Promnuchanont_ |
| **Nickname** | _Plab_ |
| **Student ID** | _692115044_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| Request | Answer |
| --- | --- |
| `GET /api/hello` | 200, the hello message |
| `GET /` (or `/index.html`, `/style.css`, `/main.js`, `/try.html`) | 200, the static file from `public` |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, menu items in that category |
| `GET /api/menu/F01` | 200, one menu item |
| `GET /api/menu/X99` | 404, `{ error: "No menu item with id X99" }` |
| `POST /api/orders` (valid body) | 201, the created order |
| `POST /api/orders` (unknown `itemId` or invalid `qty`) | 400, `{ error: "..." }` |
| `GET /api/orders` | 200, all orders |
| `DELETE /api/orders/1` | 204, no body |
| `DELETE /api/orders/999` | 404, `{ error: "No order with id 999" }` |
| `GET /api/pizza` (any other `/api` route) | 404, `{ error: "No route GET /api/pizza" }` |
| _add one row for each of your routes_ | |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_

Answer : Status 400 means invalid request data from the client, whereas 404 means the requested resource or route does not exist. Orders vanish on restart because they are kept only in a RAM array (orders) instead of a file or database.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

Answer : Yes, i use ai for task 8 to explain me how to do it.
