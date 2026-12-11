# 💰 Finance Tracker

A personal income & expense management web application with a luxurious
dark UI — gold and emerald accents, glass-style cards and smooth
animations. Track your money, see your total balance, income and expense
at a glance, follow your savings goal, and visualise your finances with
charts.

## Features

- **Luxury dark UI** — deep charcoal background with gold/emerald glow,
  glassmorphism cards, gradient typography and hover animations
- **Hero balance card** — big gradient balance with a savings-goal
  progress bar (goal amount is editable)
- **Income / expense cards** — live totals with colour-coded icons
- **Add transactions** — title, amount, type (income/expense) and category
  (Salary, Business, Food, Transport, Shopping, Bills, Education, Other)
- **Income vs Expense bar chart** and **spending-by-category donut chart**,
  both drawn with the Canvas API
- **Transaction history** — filter by All / Income / Expense, live search
  by title or category, delete any entry with one click
- **Data saved automatically** in the browser with `localStorage`
- **Fully responsive** — works on desktop and mobile, no libraries needed

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Luxury dark theme, glass cards, gradients, animations, responsive layout |
| JavaScript | App logic: add / delete / filter / search / goal / calculate |
| Canvas API | Drawing the bar chart and category donut chart |
| localStorage | Saving data in the browser |

No external library or framework is used — the whole project is a
single `index.html` file.

## How to Run

Just open `index.html` in any web browser. No server or installation
is needed.

## Hosting on GitHub Pages

1. Create a new repository on GitHub (for example `finance-tracker`).
2. Upload `index.html` (and this `README.md`) to the repository.
3. Go to **Settings → Pages**.
4. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
5. After a minute, the site will be live at
   `https://<your-username>.github.io/finance-tracker/`

## Project Structure

```
finance-tracker/
├── index.html   ← complete app (HTML + CSS + JavaScript)
└── README.md    ← this file
```
