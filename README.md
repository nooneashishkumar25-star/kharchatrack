# KharchaTrack — Personal Expense Tracker

A lightweight, single-file, offline-ready personal expense tracker built with pure HTML, CSS, and vanilla JavaScript. Designed around everyday Indian spending with Rupee (`₹`) formatting, UPI and card payment modes, live budget tracking, and automatic browser storage—no backend, database, or installation required.

## Features

- **Summary Dashboard:** Four responsive cards tracking Total Income, Total Expenses, Current Balance, and Monthly Budget Progress with an inline **Edit Budget** option and a colour-coded (green/amber/red) progress bar.
- **Add Entry Form:** Switch between Expense and Income, choose a category and payment mode (UPI, Cash, Debit/Credit Card, Net Banking), default date set to today, and clear inline validation messages.
- **Pure SVG Donut Chart:** Dynamically visualises expense share by category with total spend in the centre and a colour-coded legend.
- **Transaction History:** Real-time search, type and category filters, sorting (Newest, Oldest, Highest Amount, Lowest Amount), payment mode badges, and one-click row deletion.
- **Data Utilities & Persistence:** Pre-loaded with 6 sample Indian entries on first visit, **Export CSV**, **Reset Sample Data**, **Clear All** (with a custom confirmation modal), and automatic `localStorage` saving.
- **Light & Dark Mode:** Built-in theme toggle for comfortable viewing.

## Tech Stack

- **HTML5** — Semantic structure in a single standalone file
- **CSS3** — Responsive layout with light/dark mode styling
- **Vanilla JavaScript** — State management, inline SVG charting, filtering, sorting, CSV export, and `localStorage` persistence

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` in any modern web browser. No server or build step needed.

## Live Demo

https://nooneashishkumar25-star.github.io/kharchatrack/ *(works once you enable GitHub Pages in Settings → Pages)*

## Data Privacy

All entries are saved locally inside your browser using `localStorage`. Nothing is sent to an external server.
