# html-and-css
Lesson 20: text-transform

What is text-transform?

text-transform changes how text is displayed without changing the original HTML.

Imagine your HTML contains:

<p>hello world</p>

Using CSS:

p {
    text-transform: uppercase;
}

The browser displays:

HELLO WORLD

But the HTML is still:

<p>hello world</p>

Important: CSS only changes the appearance, not the actual text.

h1 {
    text-transform: uppercase;
}


h1 {
    text-transform: lowercase;
}

p {
    text-transform: capitalize;
}

Output:

Learning Css Is Fun

p {
    text-transform: none;
}

The text appears exactly as written in the HTML.