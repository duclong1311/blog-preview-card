# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot](jayce-tran-output.png)

### Links

- Solution URL: [My code base solution](https://github.com/duclong1311/blog-preview-card)
- Live Site URL: [Deploy page](https://blog-preview-card-alpha-taupe.vercel.app/)

## My process

### Built with

- HTML5 markup
- CSS custom properties (CSS Variables)
- CSS Flexbox
- Variable Fonts (Figtree)

### What I learned

Through this project, I gained valuable experience in:

**CSS Best Practices:**
- How to eliminate code duplication using CSS custom properties
- Proper use of CSS Variables for consistent theming
- Implementing a clean spacing system with CSS variables

**Variable Fonts:**
- Understanding the difference between static and variable fonts
- How to implement variable fonts with proper fallbacks
- Using font-weight ranges (300-900) for flexible typography

**CSS Organization:**
- Structuring CSS to avoid repetitive margin/padding declarations
- Using flexbox gap property instead of individual margins
- Creating maintainable and scalable CSS architecture

```css
/* Example of clean CSS with variables */
:root {
  --primary-yellow: hsl(47, 88%, 63%);
  --spacing-sm: 16px;
  --spacing-lg: 24px;
}

.content {
  padding: var(--spacing-lg);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}
```

### Continued development

Areas I want to focus on in future projects:

- Advanced CSS Grid layouts
- CSS animations and transitions
- Responsive design patterns
- CSS architecture methodologies (BEM, SMACSS)
- Performance optimization techniques

### Useful resources

- [CSS Custom Properties (Variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - Comprehensive guide to CSS variables
- [Variable Fonts Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Fonts/Variable_Fonts_Guide) - Understanding variable fonts implementation
- [CSS Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Complete flexbox reference
- [Frontend Mentor](https://www.frontendmentor.io/) - Great platform for practicing frontend skills

## Author

- Frontend Mentor - [@duclong1311](https://www.frontendmentor.io/profile/duclong1311)
- GitHub - [@duclong1311](https://github.com/duclong1311)