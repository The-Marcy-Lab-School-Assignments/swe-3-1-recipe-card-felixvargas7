# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
The different between the `<head>` and `<body>` sections of an HTML document, is that the `<head>` section contains information about the website not visible in the webpage, `<body>` is all the elements present in the webpage that will be visible to the user. The `<head>` holds `<meta>` elements `<title>`, which define configurations for the website as well as determines what shows up in the browser tab and what appears in search results.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
Semantic elements provide _structure_ to a webpage, allowing it to stay organized. They have names that describe their intended use. Non-semantic elements, such as `<div>`, only make boundaries of content.

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:

1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
li {
  background-color: yellow;
}
.vegetable {
  color: green;
}
#mango {
  font-weight: bold;
}
```

## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
The CSS box model consists of four parts: content, padding, border, and margin. The content correlates to the space an element occupies, such as the image of a `<img>` tag. The padding is the space around the content, still inside the border. The border is space around the padding, and the margin is the space around the border, and the space between adjacent elements. Together, they all serve the purpose of defining spacing and size of any element.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
`box-sizing: border-box` allows us to determine how the total width and height is calculated. We include this in a CSS reset because it helps us remove any default CSS style applied.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**
The `display` property allows us change how many element are arranged relative to each other, with `display: block` referring to elements stacking on top of each other, regardless of their width, `display: inline` having elements sit next to each (unaffected by `width` or `height` properties), and `display: inline-block` referring to elements sitting next to each that are also affected by `width` or `height` properties. `inline-block` would be useful to utilize when we want to keep elements on the same line, while still having control over their dimensions.
