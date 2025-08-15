# The Basic CSS selectors

![alt text](https://images.unsplash.com/photo-1507721999472-8ed4421c4af2?q=80&w=1470&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

In CSS a selector is the first part of a CSS Rule. It tells what HTML elements to apply our styles to. Here is a brief explanation of Basic CSS selectors types.

## 1. Type selectors

A *type* selector uses the HTML tag or element to select what we want to style. For example if we want to style a `<h1>` element, you would use `h1` as the selector.

***Example:***

```CSS

body {
    background-color: blue;
}

h1 {
    color: red;
}

p {
    text-align: justify;
}

```

## 2. Class selectors

The *class* selector will start with a (`.`) character. Classes are case-sensitive and will style all the elements that have that class. For example you can use the `.red` class to style the text red for all the elements using that class.

***Example:***

```CSS

.red {
    color: red;
}

```

## 3. ID selectors

The case-sensitive *ID* selectors start with a `#` instead of a period character, but is used similarly to a class selector. The difference is that an ID can only be used **once** and HTML elements can only have **one** ID assigned in attribute.

***Example:***

```CSS

#onlyMe {
    background-color: firebrick;
}

```

## 4. Universal selector

The *universal* selector is the `*` character. This will select **all** the element on your page. It is useful if you want to apply styling to the whole page.

***Example:***

```CSS

* {
    margin: 0;
    padding: 0;
}

```

For more information on CSS selectors and how they can be used, read the [MDN doc](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors#the_universal_selector).