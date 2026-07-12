# html-and-css
Lesson 19: text-decoration

What is text-decoration?

The text-decoration property adds or removes decorative lines on text.

It can:

Underline text
Add a line above text
Add a line through text
Remove the default underline from links

1️⃣ text-decoration: none

This removes any decoration.

Example:

<a href="#">Home</a>

Without CSS:

Home
____

With:

a {
    text-decoration: none;
}

2️⃣ text-decoration: underline
h2 {
    text-decoration: underline;
}

Result:

Learning CSS
────────────

Useful when you want to highlight headings or important text.

3️⃣ text-decoration: overline
h2 {
    text-decoration: overline;
}

Result:

────────────
Learning CSS

Not very common, but available.

4️⃣ text-decoration: line-through
p {
    text-decoration: line-through;
}

Result:

Learning CSS
────┼───────

Very common in shopping websites.

Example:

₹1999  ← line-through

₹999   ← Sale Price

This shows the old price.