# html-and-css
Lesson 36: Introduction to position & position: static

What is position?

The position property tells the browser:

"Where should I place this element on the page?"

By default, the browser places elements one after another.

Example:

<h1>Welcome</h1>
<p>Learning CSS</p>
<button>Click Me</button>

The browser displays them like this:

Welcome

Learning CSS

[Click Me]

No special positioning is used.

🌍 Real-Life Analogy

Imagine students standing in a queue.

Student 1

Student 2

Student 3

Student 4

Everyone stands in order.

This is position: static.

No one moves.

What are top, right, bottom, and left?

These properties move positioned elements.

top
right
bottom
left

Think of them as movement controls.

Example:

top: 20px;
left: 30px;

This means:

Move relative to the top by 20px.
Move relative to the left by 30px.
⚠️ Important Rule

With position: static:

.box {
    position: static;
    top: 50px;
}

Nothing happens.

Why?

Because static elements ignore:

top
right
bottom
left
Example
.box {
    position: static;
    top: 100px;
    left: 50px;
}

Result:

❌ No movement.

The browser ignores those properties.

🎯 Summary Table
Property	Works with position: static?
top	❌ No
right	❌ No
bottom	❌ No
left	❌ No
💼 Industry Best Practices

Most developers do not write:

position: static;

because it's already the default.

You usually write position only when you need:

relative
absolute
fixed
sticky
⚠️ Common Beginner Mistakes
❌ Mistake 1

Trying this:

.box {
    position: static;
    top: 50px;
}

Expecting the box to move.

It won't.

❌ Mistake 2

Thinking every element needs a position.

Most elements work perfectly with the default static position.

❌ Mistake 3

Confusing margin with position.

margin-top: 20px;

Adds space around an element.

top: 20px;

Moves a positioned element.

These are different concepts.