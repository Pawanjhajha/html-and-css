# html-and-css
Lesson 7: CSS Units (px)

we'll learn only px.


What is a Unit?

A unit tells the browser:

"How big should this be?"

Imagine you tell a carpenter:

❌ "Make me a table."

He'll ask:

"How big?"

You reply:

"100 centimeters wide."

Now he knows the size.

CSS works the same way.

Without a unit, the browser doesn't know the size.

h1 {
    font-size: 40px;
}

The browser thinks:

Find every <h1>

↓

Found one

↓

Read font-size

↓

Value = 40px

↓

Display the text at 40 pixels

Real-Life Analogy

Think of a ruler.

|----|----|----|----|
0   10   20   30   40

In CSS, px (pixels) is like measuring with a ruler.


What is px?

px stands for pixel.

A pixel is the smallest visible dot on a screen.

Imagine your monitor is made of millions of tiny squares:

⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜
⬜⬜⬜⬜⬜⬜⬜⬜

Each tiny square is a pixel.

Example 1: Font Size

HTML

<h1>Welcome to CSS</h1>

CSS

/* Change the text size */
h1 {

    /* Make the text 40 pixels tall */
    font-size: 40px;
}

Result:

WELCOME TO CSS

(Big heading.)

Example 2: Width

HTML

<div class="box">
    Hello
</div>

CSS

.box {

    /* Make the box 300 pixels wide */
    width: 300px;

    border: 2px solid black;
}

The browser creates a box that is exactly 300 pixels wide.

+------------------------------+
| Hello                        |
+------------------------------+

Example 3: Height
.box {

    width: 300px;

    /* Height becomes 150 pixels */
    height: 150px;

    border: 2px solid black;
}

Now the box is:

+------------------------------+
|                              |
|                              |
|          Hello               |
|                              |
|                              |
+------------------------------+

Example 4: Padding
button {

    padding: 20px;
}

This adds 20 pixels of space inside the button.

Without padding:

+--------+
| Login  |
+--------+

With padding:

+----------------+
|                |
|    Login       |
|                |
+----------------+

Example 5: Margin
button {

    margin: 20px;
}

margin adds space outside the element.

Think of it like giving the button personal space.

Element

      20px

+-------------+
|   Button    |
+-------------+

      20px
