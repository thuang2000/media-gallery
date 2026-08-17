# Media-Query-Free Grid

## Description

This project is a responsive media gallery built with HTML, CSS Grid, and Flexbox.

The card layout uses:

```css
grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
```

This allows the browser to automatically change the number of columns based on available space without using media queries.

## How to Run

1. Download or clone the repository.
2. Keep `index.html` and `styles.css` in the same folder.
3. Open `index.html` in a web browser.

## AI Assistance

### AI Tool Used

ChatGPT

### AI Prompt Used

I need to write a modern, highly responsive CSS file for this gallery page using the provided gallery HTML. The `.grid-container` must layout its child cards using CSS Grid. You must use the formula `repeat(auto-fit, minmax(300px, 1fr))` for `grid-template-columns`. I want the layout to handle responsiveness entirely on its own—the use of `@media` screen breakpoints for sizing columns is strictly forbidden. Please use relative spacing properties like em, rem, and percentages and explain how the browser decides when to wrap cards using `auto-fit` and `minmax()`.

