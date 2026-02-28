# New CSS features

---

***In the study of Front End Web Development you discover a lot of new feature when using CSS. CSS is an easy way to style HTML elements but its features changing the whole time.  In this blog I am going to discover three new features that are released last year.*** 

### Scroll button

The `::scroll-button()` pseudo-element adds accessible scroll buttons to scroll containers, giving users an additional way to navigate overflow content. To create a scroll button, simply specify a scroll direction while using the pseudo-element, and then declare the button’s content using the `content` property.

For a coding spike last year there is a way to solve a photo carrousel without using any javascript. This seemed to be an interesting way to make a carrousel with the new scroll button function you don’t have to worry about it.

The idea came from an assignment I had to make to investigate new features of CSS which are released in 2025. Because I was working on a photo mind map, my idea was to make a carrousel out of it. Came to the idea to do the scroll button to make a photo carrousel without using any javascript.

https://codepen.io/Miel-Van-Sleeuwen/pen/EayvrVL

### Container Queries

The CSS `@container` at-rule lets us apply styles to other elements depending on a container’s size or styles. It works almost the same way as a traditional `@media` query but we are not limited to only querying the viewport.

For the assignment I made with a component made for the client. A container query is an easy way to change the component layout. The query will only count on the containers size, this is nearly identical to the media query for responsive design but now you can use this for the container only.

In the small example I did with the nintendo handhelds, I changed the layout of the article when the container is smaller than 400 pixels. You could easily use media queries for this but when you have a sidebar like on the second example then it is easy to use.

https://codepen.io/Miel-Van-Sleeuwen/pen/yyaNpeq

### Appearance: Base Select

The last feature I am going to investigate is the Appearance: Base Select. This will allow dropdown menu which is fully made of CSS styling. This comes mostly by the fact that the select control is too difficult to style.

With the appearance: base select it is easier for styling the select form which results to a better accessibility and performance aswel. The important factor of this is that it only works on chrome and is not working on other browsers.

With codepen, I tested this feature. I made a select item with options to choose from in this case animals. you can style the select element very easily. However this only works on Google Chrome so there is less of browser support. This tool is only easy if you want less javascript to your website to have a better performance and still accesibility.

https://codepen.io/Miel-Van-Sleeuwen/pen/XJjbVxr

### Conclusion

These three CSS features makes it very easy to code only with CSS. The container feature would be my favorite because you can play a lot more with the overall layout of a website. This is something I will probably use in the future. The world of CSS is constantly changing. Making exercises makes it clear a lot more.

**sources**

CSS-tricks [**[Daniel Schwarz](https://css-tricks.com/author/danielschwarz/)**](https://css-tricks.com/author/danielschwarz/)  on May 6, 2025

CSS tricks [**[Juan Diego Rodríguez](https://css-tricks.com/author/monknow/)**](https://css-tricks.com/author/monknow/)  on Sep 22, 2024

**A Friendly Introduction to Container Queries - Josh Comeau on Nov 4th, 2024**

**Future of CSS: Select styling without the hacks - [[Andrew Bone](https://dev.to/link2twenty)](https://dev.to/link2twenty) on Mar 10th, 2025**