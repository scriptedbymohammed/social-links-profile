# Frontend Mentor - Social links profile solution
 
This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).
 
## Table of contents
 
- [Overview](#overview)
- [My process](#my-process)
- [Author](#author)
 
## Overview
 
### The challenge
 
Users should be able to:
 
- See hover and focus states for all interactive elements on the page
 
### Screenshot
 
![Social links profile card](./assets/images/site-preview.png)
 
### Links
 
- Solution URL: [Add solution URL here](https://github.com/scriptedbymohammed/social-links-profile)
- Live Site URL: [Add live site URL here](https://scriptedbymohammed.github.io/social-links-profile/)
 
## My process
 
### Built with
 
- HTML5
- CSS custom properties
- Flexbox
- Google Fonts (Inter)
 
### What I learned
 
I practiced centering a card on the page with Flexbox:
 
```css
#home {
  min-height: 100dvh;
  display: flex;
  align-items: center;
  justify-content: center;
}
```
 
I also used CSS variables to keep the colors consistent, and added a smooth transition to the links:
 
```css
#home .card .links a {
  transition: color 0.2s ease-out, background-color 0.2s ease-in-out;
}
 
#home .card .links a:hover {
  color: var(--grey-900);
  background-color: var(--green);
}
```
 
### Continued development
 
I want to get better at matching designs accurately (spacing, sizes and font weights), and at building responsive, accessible layouts.
 
### AI Collaboration
 
I used Claude to compare my CSS with the design. It helped me spot differences in sizes, spacing and font weights, and suggested adding a keyboard focus state.
 
## Author
 
- Name - Mohamed Tamer
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
 