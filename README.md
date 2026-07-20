# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).  

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

<img width="883" height="464" alt="image" src="https://github.com/user-attachments/assets/8e3dffd6-6638-41e6-bfde-0a6428c86b1e" />

Active state:

<img width="832" height="460" alt="image" src="https://github.com/user-attachments/assets/eb8b0302-e1c7-4963-85fb-a63fb35fff48" />




### Links

- Live Site URL: https://songsofia839-oss.github.io/blog-review-card/

## My process

### Built with

- CSS
- HTML
- Flexbox
- [Styled Components](https://styled-components.com/) - For styles

### What I learned

- Create interactive features with links, like hiding the default underline, and making a smooth transition when hovering
```css
.title a {
    text-decoration: none;
    color: hsl(0, 0%, 7%);
    transition: color 0.2s ease; /*smooth transition*/
}
.title a:hover {
    color: hsl(47, 88%, 63%);
    cursor: pointer;
}
```

- Use inline-block to wrap the content with respect to padding, width, and height
```css
.special {
    display: inline-block;
    background-color: hsl(47, 88%, 63%);
    padding: 6px 12px;
    border-radius: 4px;
}
```

- Adding box-shadow to only the bottom and right side of the box
```css
box-shadow: 8px 8px 0 black; /*move down & right 8px*/
```

### Continued development

- continue to explore the pattern and relations of padding, border, and margin.
- ways to import and apply fonts
- interactive functions in CSS

### AI Collaboration

I've used ChatGPT most of the time when I encounter an unmanageable problem or issue, and when I need to use special functions like creating an interactive feature. 
