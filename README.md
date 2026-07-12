# html-and-css
Lesson 15: font-size

What is font-size?

The font-size property controls how large or small the text appears.

Example:

h1 {
    font-size: 40px;
}

This tells the browser:

"Display the <h1> text at 40 pixels."

🧠 Browser Thinking

HTML

<h1>Welcome</h1>

CSS

h1 {
    font-size: 40px;
}

The browser thinks:

Find the <h1>

↓

Read font-size

↓

40px

↓

Display the text at 40px
🌍 Real-Life Analogy

Imagine writing on a whiteboard.

You can write:

✏️ Small letters

hello

Or:

🖍️ Large letters

HELLO

The message is the same.

Only the size changes.

That's exactly what font-size does.

Example 1
p {
    font-size: 16px;
}

Result:

Normal paragraph text.

Example 2
h1 {
    font-size: 48px;
}

Result:

A large heading.

Example 3
small {
    font-size: 12px;
}

Result:

Small text, often used for notes or copyright information.

Which Unit Should You Use?

There are several options.

1️⃣ px
font-size: 20px;
Fixed size.
Easy to understand.
Doesn't scale automatically with the root font size.
2️⃣ rem ⭐ (Recommended)
font-size: 1.5rem;

If:

html {
    font-size: 16px;
}

Then:

1.5 × 16 = 24px

Benefits:

Consistent across the website.
Easier to scale the entire site by changing one value.