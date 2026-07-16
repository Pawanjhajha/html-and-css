# html-and-css
Lesson 39: position: fixed

What is position: fixed?

An element with:

position: fixed;

is fixed relative to the browser window (viewport).

This means:

✅ It stays in the same position.
✅ It does not move when the page scrolls.
✅ It is removed from the normal document flow.

Real-Life Analogy

Imagine a sticker on your laptop screen.

+----------------------------+
| ⭐ Important               |
|                            |
|                            |
|                            |
+----------------------------+

Now you scroll the webpage.

The webpage moves...

But the sticker stays in the same place because it's attached to the screen, not the webpage.

That's exactly how position: fixed works.

📌 Syntax
.box {
    position: fixed;
}

Now you can use:

top
right
bottom
left
Example 1: Floating Chat Button

HTML

<button class="chat-btn">💬 Chat</button>

CSS

.chat-btn {
    position: fixed;

    bottom: 20px;
    right: 20px;
}

Result:

----------------------------
|                          |
|                          |
|                          |
|                    💬    |
----------------------------

Scroll the page...

The button doesn't move.

Example 2: Fixed Header

HTML

<header>
    My Website
</header>

CSS

header {
    position: fixed;

    top: 0;
    left: 0;

    width: 100%;
}

Result:

-------------------------
HEADER
-------------------------

Content...

Content...

Content...

Even while scrolling, the header stays at the top.

💼 Industry Best Practices
Floating Chat Button
.chat {
    position: fixed;
    bottom: 20px;
    right: 20px;
}
Back to Top Button
.top-btn {
    position: fixed;
    bottom: 30px;
    right: 30px;
}
Fixed Navigation Bar
nav {
    position: fixed;

    top: 0;
    width: 100%;
}
⚠️ Common Beginner Mistakes
❌ Mistake 1

Forgetting content goes under a fixed header.

Example:

header {
    position: fixed;
    top: 0;
}

The page content may start behind the header.

✅ Fix:

body {
    padding-top: 70px;
}

This creates space for the fixed header.

❌ Mistake 2

Using fixed when you want the element to move with its parent.

If the element should move with a card or section, use:

position: absolute;

instead.

❌ Mistake 3

Using too many fixed elements.

Too many floating buttons can block important content and create a poor user experience.