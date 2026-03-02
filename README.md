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

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: https://github.com/The-Queen-Builds/my-blog-preview-card-project
- Live Site URL: https://the-queen-builds.github.io/my-blog-preview-card-project/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

I learned a lot from this project!
First off, it reinforced some core CSS concepts;
I learned about a modern CSS property-value called width: fit-content;. This is a great way to ensure that design grows as content grows, especially because the content is block level.
Also, I learnt even more about how the anchor tag works! Can you imagine that the pseudo-classes, hover, active and focus have to be in that cascading order for the link to actually produce an effect when hovered upon? I was actually trying to make all the properties of hover, active and focus produces the same result. This was reinforced learning and I see this is the beauty of project-based learning.

Moreover, coming to responsive design, I found it fascinating once more. I initially set the padding for the mobile view to be a particular value, when I view it in desktop view, the padding, undoubtedly needed to be removed. So, I set the padding to zero. This alone made the card shift totally upwards, leaving no space between it and the top of the browser window. The magic beautifully happened after I added a min-height of 100vh, the flow was seamlessly wonderful!

```html
<h4 class="learn">Learning</h4>
```

```css
.learn {
  background-color: var(--yellow);
  width: fit-content;
  padding: 0.5rem 0.5rem;
  border-radius: 0.2em;
}
```

### Continued development

For continued development, since I am not design-centric but rather logical, I can't wait to lay my hands on wonderful javascript projects, can't wait to solve actual problems.

### Useful resources

I created a directory for my frontend projects in Deepseek AI already and tailored its answers to my beginner and future needs, this helps with confusing points and practices.

## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@The-Queen-Builds](https://www.frontendmentor.io/profile/The-Queen-Builds)
- Twitter - [@EbimoboereLaye](https://www.twitter.com/EbimoboereLaye)
