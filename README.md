# html-and-css
Why Was rem Created?

Before rem existed, developers used only em.

But em had a problem.

Let's see why.

 Real-Life Story

Imagine a family.

Grandfather
    │
 Father
    │
 Son

If the grandfather is rich, the father is rich.

If the father is rich, the son is also rich.

Everything depends on the previous generation.

em behaves like this.

One element depends on its parent.

If the parent changes, the child changes.

Sometimes this is useful.

Sometimes it becomes confusing.

The Problem with em

HTML

<div class="parent">

    <p class="child">
        Hello CSS
    </p>

</div>

CSS

.parent {
    font-size: 20px;
}

.child {
    font-size: 2em;
}

Let's think like the browser.

Parent font-size = 20px

↓

Child font-size = 2em

↓

2 × 20px

↓

40px

Everything is okay.

Now imagine another parent.

.parent {
    font-size: 30px;
}

Now the child becomes:

2 × 30px

=

60px

The child changed without changing its own CSS.

This can become difficult to manage in large projects.

Solution: rem

rem stands for:

Root EM

The word Root means:

Start from the top of the HTML document.

The root element in HTML is:

<html>

So:

em → Depends on the current element/parent font size.
rem → Depends on the root (<html>) font size.
⭐ Golden Rule
em  → Relative to the current element's font size.

rem → Relative to the root (<html>) font size.

If you remember just this one rule, you'll understand rem.

Visual
<html>  ← Root
│
├── body
│
├── div
│
├── p
│
└── button

rem always looks up to <html>, not to its parent.

🧠 Browser Thinking

CSS

html {
    font-size: 16px;
}

h1 {
    font-size: 2rem;
}

Browser:

Root font-size?

↓

16px

↓

2rem

↓

2 × 16

↓

32px

Result:

The heading becomes 32px.

Example 1
html {
    font-size: 16px;
}

p {
    font-size: 1rem;
}
1 × 16

=

16px
Example 2
html {
    font-size: 16px;
}

h1 {
    font-size: 3rem;
}
3 × 16

=

48px
Example 3
html {
    font-size: 20px;
}

button {
    font-size: 2rem;
}
2 × 20

=

40px

Notice something?

The button doesn't care about its parent.

It only cares about <html>.


Industry Best Practice

Most professional developers use:

rem → For font sizes.
em → For padding inside buttons or components.

Example:

html {
    font-size: 16px;
}

button {
    font-size: 1rem;
    padding: 0.75em 1.5em;
}

Why?

Text stays consistent across the website (rem).
Padding scales nicely with the button's text (em).
⚠️ Common Beginner Mistake

Many beginners think:

1rem = 16px

Not always.

It's only 16px if the root font size is 16px.

If you write:

html {
    font-size: 20px;
}

Then:

1rem = 20px


Modern Blog Card
HTML
<div class="blog-card">

    <h1>Learning CSS</h1>

    <p>CSS is fun when you understand it.</p>

    <button>Read More</button>

</div>
CSS
html {
    font-size: 16px;
}

.blog-card {
    width: 320px;
    border: 2px solid black;
    padding: 20px;
}

h1 {
    font-size: 2rem;
}

p {
    font-size: 1rem;
}

button {
    font-size: 1rem;
    padding: 0.75em 1.5em;
}