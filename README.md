# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

The challenge was to build out a recipe page and get it looking as close to the design as possible. My personal goal for this project was to practice **Clean Code**, **Semantic HTML**, and **Modern CSS** techniques.

### Screenshot

<div align="center">
  <table>
    <tr>
      <td align="center" valign="top">
        <b>Desktop View</b>
        <br />
        <img src="./screenshot-desktop.png" width="500px" alt="Desktop View">
      </td>
      <td align="center" valign="top">
        <b>Mobile View</b>
        <br />
        <img src="./screenshot-mobile.png" width="220px" alt="Mobile View">
      </td>
    </tr>
  </table>
</div>

### Links

- Solution URL: [https://github.com/BaskoroR725/04-Recipe-page.git](https://github.com/BaskoroR725/04-Recipe-page.git)
- Live Site URL: [https://baskoror725.github.io/04-Recipe-page/](https://baskoror725.github.io/04-Recipe-page/)

## My process

### Built with

- **Semantic HTML5** - Using appropriate tags like `<article>`, `<header>`, and `<section>`.
- **CSS Custom Properties** - For consistent color and typography management.
- **BEM (Block Element Modifier)** - For organized and maintainable class naming.
- **CSS Grid** - To handle internal spacing and layout alignment.
- **Mobile-first workflow** - Starting from small screens and scaling up.
- **CSS Logical Properties** - Using modern spacing techniques (e.g., `margin-block`).
- **Fluid Typography** - Implementing `clamp()` for responsive font sizing.

### What I learned

This project was a great refresher on fundamental CSS. I learned how to use **CSS Logical Properties**, which are direction-independent and great for internationalization.

I also focused on **Accessibility (a11y)**, ensuring the document has a clear heading hierarchy and respects user preferences for reduced motion:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms;
    transition-duration: 0.01ms;
    scroll-behavior: auto;
  }
}
```

Another highlight was using clamp() to create typography that adapts to the screen size without needing dozens of media queries:

```css
.recipe-card__title {
  font-family: var(--ff-serif);
  font-size: clamp(2rem, 5vw, 2.5rem);
  line-height: 1.1;
}
```

### Author

Baskoro Ramadhan
