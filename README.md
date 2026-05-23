# Roomcraft - Frontend Mentor solution

This is a solution to the [Room homepage challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/room-homepage-BtdBY_ENq). This challenge focuses on building a responsive marketing homepage with a hero slider, mobile navigation, and clean visual hierarchy.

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
- [Getting started](#getting-started)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Navigate the slider using either their mouse/trackpad or keyboard

### Screenshot

![](./preview.jpg)

### Links

- Solution URL: [Add your Frontend Mentor solution URL here](#)
- Live Site URL: [Add your live site URL here](#)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Flexbox
- Mobile-first responsive workflow
- Vue 3 (Options API)
- Vue CLI

### What I learned

This project helped reinforce responsive layout planning for both desktop and mobile from one component structure. It also improved my confidence with keyboard-accessible interactions in slider UI.

One implementation detail I focused on was keeping slide content centralized in data and deriving the active slide through computed state.

```js
computed: {
  currentSlide() {
    return this.slides[this.activeSlideIndex]
  }
}
```

I also practiced clean control logic for cycling through slides in both directions:

```js
nextSlide() {
  this.activeSlideIndex = (this.activeSlideIndex + 1) % this.slides.length
},
previousSlide() {
  this.activeSlideIndex = (this.activeSlideIndex - 1 + this.slides.length) % this.slides.length
}
```

### Continued development

In future projects, I want to continue improving:

- Accessibility testing (focus states, landmark usage, and ARIA patterns)
- Pixel-level design matching across wider desktop screen sizes
- Animation polish for transitions without affecting performance

### Useful resources

- [Frontend Mentor](https://www.frontendmentor.io/) - Challenge brief and community standards for responsive implementation.
- [Vue.js Documentation](https://vuejs.org/guide/introduction.html) - Helpful for structuring reactive UI state and component logic.
- [MDN Web Docs](https://developer.mozilla.org/) - Reference for responsive CSS and accessibility behavior.

### AI Collaboration

No AI tools were used in building this project.

## Getting started

To run this project locally:

```bash
npm install
npm run serve
```

For production build:

```bash
npm run build
```

For linting:

```bash
npm run lint
```

## Author

- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)

## Acknowledgments

Completed independently as part of Frontend Mentor practice.
