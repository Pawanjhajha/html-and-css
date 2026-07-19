# html-and-css
Lesson 46: justify-content

🧠 First: Remember the Main Axis

When:

flex-direction: row;

the main axis is horizontal.

When:

flex-direction: column;

the main axis becomes vertical.

🤔 What does justify-content do?

It controls how flex items are positioned along the main axis.

Think of it as asking:

“How should I distribute the empty space?”

Base Example
HTML
<div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
</div>
CSS
.container {
    display: flex;
    height: 120px;
    border: 2px solid #333;
}

.item {
    width: 70px;
    height: 70px;
    background: steelblue;
    color: white;
}

We’ll only change justify-content.

1️⃣ flex-start (Default)
.container {
    justify-content: flex-start;
}


Items start from the left.

Extra space stays on the right.

✅ This is the default behavior.

2️⃣ center
.container {
    justify-content: center;
}

Items move to the center.

Equal space on both sides.

💡 Very common for buttons and navigation.

3️⃣ flex-end
.container {
    justify-content: flex-end;
}


Items move to the right.

Empty space stays on the left.

Useful for action buttons.

4️⃣ space-between
.container {
    justify-content: space-between;
}


First item touches the start.

Last item touches the end.

Remaining space is distributed between items.

💡 Perfect for navigation bars.

5️⃣ space-around
.container {
    justify-content: space-around;
}

Each item gets space around it.

Edge spaces are smaller than the spaces between items.

6️⃣ space-evenly
.container {
    justify-content: space-evenly;
}


All spaces are exactly equal.

This is often the easiest value to understand visually.

💼 Real-World Use Cases
Navigation Bar
nav {
    display: flex;
    justify-content: space-between;
}

⚠️ Common Beginner Mistakes
❌ Mistake 1: Using justify-content without Flexbox
.container {
    justify-content: center;
}

Nothing happens.

✅ Correct:

.container {
    display: flex;
    justify-content: center;
}
❌ Mistake 2: Confusing justify-content with text-align

text-align: center → centers text.

justify-content: center → centers flex items.

❌ Mistake 3: Forgetting the Main Axis

With:

flex-direction: column;

justify-content works vertically, not horizontally.