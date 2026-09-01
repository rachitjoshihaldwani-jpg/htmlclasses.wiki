# INTRODUCTION

[HTML Classes](https://www.tpointtech.com/html-classes) are an important part of modern web development. The class attribute allows developers to group HTML elements and apply the same CSS styles or JavaScript behavior to multiple elements.

A single class can be assigned to different HTML elements, and an element can also have multiple classes. This makes classes useful for creating reusable and maintainable web page designs.

In this article, we will learn what HTML classes are, how to define and use them, how multiple classes work, and how JavaScript can interact with class names.

**What Is an HTML Class?**

An HTML class is a name assigned to one or more HTML elements using the class attribute.

The basic syntax is:

<tag class="classname">Content</tag>

For example:

<h1 class="heading">Welcome to My Website</h1>

Here, heading is the class name assigned to the <h1> element.

The class name can then be selected in CSS using a period (.):

.heading {
    color: blue;
}

Classes are primarily used with CSS and JavaScript to apply styles or behavior to groups of elements.

How to Define an HTML Class

A class can be defined inside a <style> element or in an external CSS file.

For example:

<!DOCTYPE html>
<html>
<head>
    <style>
        .heading {
            color: green;
            background-color: black;
            font-family: Arial, sans-serif;
        }
    </style>
</head>
<body>

    <h1 class="heading">First Heading</h1>
    <h2 class="heading">Second Heading</h2>
    <p class="heading">This is a paragraph.</p>

</body>
</html>

The same heading class is applied to three different elements.

This means the same CSS rules can be reused without writing separate styles for each element.

Using the Class Attribute

To assign a class to an HTML element, add the class attribute inside the opening tag:

<p class="description">
    This is a description.
</p>

The CSS class selector starts with a period:

.description {
    font-size: 18px;
    color: darkblue;
}

The browser applies these styles to elements that have the description class.

Example of an HTML Class

Consider a simple fruit section:

<style>
    .fruit {
        background-color: orange;
        color: white;
        padding: 10px;
    }
</style>

<h2 class="fruit">Mango</h2>
<p>Mango is a popular fruit.</p>

<h2 class="fruit">Apple</h2>
<p>Apple is another popular fruit.</p>

<h2 class="fruit">Orange</h2>
<p>Orange is rich in vitamin C.</p>

In this example, all three <h2> elements use the fruit class.

The paragraphs do not have the class, so the .fruit styles are not applied to them.

Using the Same Class with Different HTML Elements

A class does not have to be limited to one particular HTML element.

For example:

<style>
    .highlight {
        background-color: yellow;
        padding: 10px;
    }
</style>

<h2 class="highlight">Important Heading</h2>

<p class="highlight">
    This paragraph is also highlighted.
</p>

<div class="highlight">
    This is a highlighted section.
</div>

The same highlight class can be used with <h2>, <p>, and <div> elements.

This makes classes highly reusable when designing web pages.

Using Multiple Classes

An HTML element can have more than one class.

Multiple class names are separated by spaces.

<h2 class="fruit center">Mango</h2>

Here, the element has two classes:

fruit
center

The corresponding CSS could be:

.fruit {
    background-color: orange;
    color: white;
    padding: 10px;
}

.center {
    text-align: center;
}

The <h2> receives styles from both classes.

This is useful when different classes represent different aspects of an element, such as its appearance, layout, or state.

Using HTML Classes with External CSS

For larger websites, CSS is commonly stored in a separate file instead of placing all styles directly inside the HTML document.

For example, create a file named styles.css:

.fruit {
    background-color: orange;
    color: white;
    padding: 10px;
}

Then connect it to the HTML document:

<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <h2 class="fruit">Mango</h2>
    <p class="fruit">Mango is a popular fruit.</p>

</body>
</html>

External CSS helps keep HTML and styling separate and makes styles easier to reuse and maintain.

Combining Element Selectors with Classes

CSS allows you to target a specific HTML element that has a particular class.

For example:

p.fruit {
    font-size: 18px;
    font-style: italic;
}

This selector applies the styles only to <p> elements with the fruit class.

For example:

<h2 class="fruit">Mango</h2>

<p class="fruit">
    Mango is a popular fruit.
</p>

The CSS affects the paragraph but not the heading.

This technique is useful when the same class is used across different element types but you need different styling for each type.

Using Classes with JavaScript

HTML classes can also be used with JavaScript.

JavaScript can find elements based on their class names and modify their content, styles, or behavior.

One traditional method is getElementsByClassName().

Example:

<h2 class="fruit">Mango</h2>
<p class="fruit">Mango is a popular fruit.</p>
<h2 class="fruit">Apple</h2>

<button onclick="hideFruits()">Hide Fruits</button>

<script>
    function hideFruits() {
        const elements =
            document.getElementsByClassName("fruit");

        for (let element of elements) {
            element.style.display = "none";
        }
    }
</script>

When the button is clicked, JavaScript finds elements with the fruit class and hides them.

The referenced tutorial demonstrates this type of class-based JavaScript interaction.

Using querySelectorAll() with Classes

Modern JavaScript also provides querySelectorAll(), which supports CSS-style selectors.

For example:

const elements = document.querySelectorAll(".fruit");

elements.forEach(element => {
    element.style.display = "none";
});

The .fruit selector finds elements with the fruit class.

querySelectorAll() is useful when you need more flexible CSS-style selection.

**Conclusion**

The HTML class attribute is an essential tool for creating reusable and maintainable web pages. A class can be assigned to multiple HTML elements, styled using CSS, and accessed through JavaScript.

You can also combine multiple classes on the same element and reuse one class across different HTML tags. For larger projects, external CSS files provide a cleaner way to manage class-based styles.

Understanding HTML classes is an important step toward learning CSS and JavaScript because classes provide a connection between HTML structure, visual styling, and interactive behavior.