What is a Selector?

A selector tells the browser:

"Which HTML element(s) should I apply this CSS to?"

Think of it like giving instructions.

Imagine you're a teacher.

You say:

"All students wearing blue shirts, stand up."

Only those students stand up.

In CSS, the selector is like saying "students wearing blue shirts"—it chooses which elements receive the styles.

Our HTML

We'll use this HTML throughout today's lesson.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selectors</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Welcome to CSS</h1>

    <h2>Learning Selectors</h2>

    <p>First paragraph.</p>

    <p>Second paragraph.</p>

    <button>Save</button>

    <button>Delete</button>

</body>
</html>
Type 1: Element Selector

An element selector selects HTML elements by their tag name.

Example:

h1 {
    color: blue;
}
Commented Version
/* Select every <h1> element */
h1 {

    /* Change the text color to blue */
    color: blue;
}

The browser thinks:

Find every <h1> on the page and make it blue.

Another example:

p {
    color: green;
}

The browser thinks:

Find every <p> and make it green.

Since we have two paragraphs, both become green.

First paragraph.   ✅ Green

Second paragraph.  ✅ Green

Buttons:

button {
    background-color: black;
    color: white;
}

Both buttons become black.

Save      ✅

Delete    ✅
How the Browser Works

Suppose the HTML is:

<h1>Welcome</h1>

<p>Hello</p>

<p>CSS</p>

<button>Click</button>

The browser reads:

h1

It asks:

Is this h1?

Yes.

Apply CSS.

Next:

Is this p?

No.

Skip.

Then:

Is this p?

No.

Skip.

Then:

Is this button?

No.

Skip.

Now it reads:

p

It checks every element again.

h1 ?

No.

p ?

Yes.

Apply CSS.

Next p ?

Yes.

Apply CSS.

button ?

No.

That's why both paragraphs change.