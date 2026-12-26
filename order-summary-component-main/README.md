# Frontend Mentor - Order summary card solution

This is a solution to the [Order summary card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)


## Overview

### The challenge

Users should be able to:

- See hover states for interactive elements

### Screenshot

![](./images/live_site_screenshot.png)

### Links

- Solution URL: [Solution URL](https://www.frontendmentor.io/solutions/mobile-first-responsive-order-summary-component-v9u4Acm2dW)
- Live Site URL: [Live site URL](https://da-isaacudofia.github.io/order-summary-component-main/order-summary-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

Working through this project helped me combine CSS Grid and Flexbox intentionally—using CSS Grid to center the main card on the viewport and Flexbox inside the Annual Plan row to align the icon, stacked plan details, and right-aligned action link cleanly.
I also learned how to shape soft, downward-directional box-shadow effects using a 0 horizontal offset, a negative spread radius, and semi-transparent hsla() colors, as well as how to swap SVG wave backgrounds responsively with @media queries:

```css
.payment-plan {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px 20px;
  background-color: var(--Blue-50);
  border-radius: 12px;
}

.payment-plan a {
  margin-left: auto;
  font-weight: 700;
  color: var(--Blue-700);
  transition: color 0.2s ease;
}

button {
  box-shadow: 0 18px 20px -8px hsla(245, 75%, 52%, 0.35);
  transition: background-color 0.2s ease;
}

```


### Continued development

In future projects, I want to continue refining:
• Responsive spacing and fluid typography (rem and clamp()) across mobile and desktop breakpoints
• Consistent keyboard :focus-visible states alongside :hover transitions
• Writing clear, descriptive Git commit messages from the start of each project

### Useful resources

- [MDN Web Docs - box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) - Helped clarify how blur radius, negative spread radius, and hsla() alpha values work together to create soft directional shadows.
- [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-complete-guide-to-flexbox/) - This is an amazing article which helped me finally understand XYZ. I'd recommend it to anyone still learning this concept.


### AI Collaboration

Describe how you used AI tools (if any) during this project. This helps demonstrate your ability to work effectively with AI assistants.

- I used Gemini as an assistant.
- I used an AI assistant during this build to review my HTML semantics and accessibility attributes (alt="" and aria-hidden="true" on decorative graphics), troubleshoot CSS box-shadow syntax and :hover transitions, and verify responsive layout techniques between Flexbox and Grid.
- Everything worked well except the google fonts link, Gemini seems ti have a problem with links.


## Author

- Github - [@DA-IsaacUdofia](https://github.com/DA-IsaacUdofia)
- Frontend Mentor - [@DA-IsaacUdofia](https://www.frontendmentor.io/profile/DA-IsaacUdofia)
- Twitter - [@DA_IsaacUdofia](https://x.com/DA_IsaacUdofia)


## Acknowledgments

I would like to thank my mentor that snt me the this challenge, Enobong Johnson.
