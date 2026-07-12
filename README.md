# html-and-css
Module 4: CSS Display & Layout Basics
Lesson 33: display

What is display?

Every HTML element is like a box.

The display property tells the browser how that box should behave.

Think of it as giving instructions to the browser:

Should the element take the whole line?
Should it stay beside other elements?
Should it be hidden?

That's what display controls.

Real-Life Analogy

Imagine seats in a movie theater.

🎟️ Block

One person books the entire row.

[Alice               ]
[Bob                 ]
[Charlie             ]

Each person gets a new row.

🎟️ Inline

People sit next to each other.

[Alice][Bob][Charlie]
🎟️ Inline-Block

People sit together, but each seat can have a fixed width and height.

[ Alice ][  Bob  ][Charlie]
🎟️ None

The person doesn't come to the theater.

[Alice][Charlie]

Bob is completely gone.

🧠 Browser Thinking

HTML

<h1>Title</h1>
<p>Paragraph</p>
<button>Click</button>

Browser:

h1 → block

↓

p → block

↓

button → inline-block

Every HTML element has a default display type.

1️⃣ display: block
display: block;

A block element:

Starts on a new line.
Takes the full available width.
Can have width and height.

Example:

<div>One</div>
<div>Two</div>
<div>Three</div>

Output:

One

Two

Three

Each element gets its own line.

Common Block Elements
<div>
<p>
<h1> to <h6>
<section>
<header>
<footer>
2️⃣ display: inline
display: inline;

An inline element:

Stays on the same line.
Takes only the width it needs.
Ignores width and height.

Example:

<span>HTML</span>
<span>CSS</span>
<span>JavaScript</span>

Output:

HTML CSS JavaScript
Common Inline Elements
<span>
<a>
<strong>
<em>
3️⃣ display: inline-block
display: inline-block;

This combines the best of both worlds.

It:

Stays on the same line.
Accepts width and height.

Example:

.box {
    display: inline-block;
    width: 150px;
    height: 100px;
    background: lightblue;
}

Output:

+------+ +------+ +------+
| Box1 | | Box2 | | Box3 |
+------+ +------+ +------+
4️⃣ display: none
display: none;

The element:

Is completely hidden.
Takes no space.
Acts as if it doesn't exist.

Example:

p {
    display: none;
}

The paragraph disappears completely.

Common Beginner Mistakes
❌ Mistake 1

Trying to set width on an inline element.

span {
    width: 200px;
}

Nothing happens because span is inline.

✅ Fix:

span {
    display: inline-block;
    width: 200px;
}
❌ Mistake 2

Using display: none when you still want the element to take up space.

display: none removes the element completely.

(You'll later learn visibility: hidden, which hides the element but keeps its space.)

❌ Mistake 3

Making every element inline-block.

Use the right display type for the situation instead of changing everything