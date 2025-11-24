# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### Links

- Solution URL: [Github](https://github.com/0xblur/recipe-page)
- Live Site URL: [Github Pages](https://0xblur.github.io/recipe-page)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid

### What I learned

- `:last-child` selects the element only if it's the last child of its parent. This was useful when I wanted to give a bottom margin just to the last section of the component.
- If you don't give horizontal margins that scale (i.e. they go from `2rem` to `0rem`) using relative units, then your component won't be centered correctly as it resizes.
- You can give an element horizontal or vertical margins using `margin-inline` or `margin-block`
- You the list marker using the pseudo-selector `::marker`
- [[CSS/Nesting]] is equivalent to using the descendant combinator a.k.a. white space
- When styling tables,
	- you usually use the property `border-collapse: collapse;` in order to make borders collapse and merge with each other. Otherwise, there will be 2 lines between rows and columns
	- you usually use the property `table-layout: fixed;`in order to avoid columns to scale down or up based on the content. In other words, it makes the column width `fixed`

### Continued development

- How does margins and paddings interact (collapse) between each other?
- When are `@container` queries better than `@media` queries?

### Useful resources

- https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/
- https://web.dev/learn/css/sizing

## Author

- Website - [@0xblur](https://github.com/0xblur)
- Frontend Mentor - [@0xblur](https://www.frontendmentor.io/profile/0xblur)
