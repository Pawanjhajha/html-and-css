# html-and-css
Lesson 35: overflow

What is overflow?

Sometimes the content inside an element is bigger than the element itself.

The overflow property tells the browser:

"What should I do with the extra content?"

🌍 Real-Life Analogy

Imagine you have a small box.

📦 Small box

+----------+
| Books 📚 |
| Books 📚 |
| Books 📚 |
| Books 📚 |
+----------+

But you have 10 books and the box only fits 4.

What should happen?

Let the books spill out? (visible)
Hide the extra books? (hidden)
Add a scrollbar? (scroll)
Add a scrollbar only when needed? (auto)

That's exactly what overflow controls.

🧠 Browser Thinking

HTML

<div class="box">
    Very long content...
</div>

CSS

.box {
    width: 250px;
    height: 120px;
    overflow: auto;
}

Browser:

Draw the box

↓

Put the content inside

↓

Content is larger?

↓

Yes

↓

Show scrollbar only if needed

Syntax
overflow: visible;

Default value.

overflow: hidden;

Hide extra content.

overflow: scroll;

Always show scrollbars.

overflow: auto;

Show scrollbars only if needed.

Industry Best Practices
Chat Window
.chat {
    height: 400px;
    overflow-y: auto;
}
Code Block
pre {
    overflow-x: auto;
}

Long lines can scroll horizontally instead of breaking the layout.