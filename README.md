# html-and-css
Lesson 48: flex-wrap

🤔 What is flex-wrap?

flex-wrap controls:

“Should flex items stay on one line, or can they move to the next line?”

Think of people standing in a queue.

nowrap → everyone must stay in one row.

wrap → when the row is full, people move to the next row.

🧠 Browser Thinking

CSS

.container {
    display: flex;
    flex-wrap: wrap;
}

Browser:

Place items in a row.

Is there enough space?

Yes → keep placing items.

No → move the next item to a new line.

📌 Syntax
.container {
    display: flex;
    flex-wrap: wrap;
}
Base Example
HTML
<div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
    <div class="item">4</div>
    <div class="item">5</div>
</div>
CSS
.container {
    display: flex;
    width: 320px;
    border: 2px solid #333;
}

.item {
    width: 120px;
    height: 70px;
    margin: 5px;

    background: steelblue;
    color: white;
}

1️⃣ nowrap (Default)
.container {
    flex-wrap: nowrap;
}
All items stay on one line.

They may shrink or overflow.

This is the default behavior.

⚠️ Not good for small screens.

2️⃣ wrap ⭐ Most Important
.container {
    flex-wrap: wrap;
}

Items move to the next line automatically.

This is what we use for responsive layouts.

3️⃣ wrap-reverse
.container {
    flex-wrap: wrap-reverse;
}

Items still wrap.

New lines appear in the opposite direction.

Rarely used in real projects.

💼 Real-World Use Cases
Responsive Card Grid
.cards {
    display: flex;
    flex-wrap: wrap;
}
Tags / Chips
.tags {
    display: flex;
    flex-wrap: wrap;
}
Image Gallery
.gallery {
    display: flex;
    flex-wrap: wrap;
}
Why Wrapping is Important
Without Wrap

On a mobile screen:

Cards become too small.

With Wrap

Cards stay readable and move to new rows.

This is responsive design.

⚠️ Common Beginner Mistakes
❌ Mistake 1: Forgetting display: flex
.container {
    flex-wrap: wrap;
}

Nothing happens.

✅ Correct:

.container {
    display: flex;
    flex-wrap: wrap;
}
❌ Mistake 2: Giving Items Huge Widths
.item {
    width: 500px;
}

If the container is smaller, wrapping may look broken.

Use reasonable widths.

❌ Mistake 3: Using wrap-reverse Accidentally

It can make the layout appear upside down.

Use wrap unless you specifically need reverse wrapping.