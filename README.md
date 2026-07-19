# html-and-css
Lesson 47: align-items

First: Main Axis vs Cross Axis

When:

flex-direction: row;

Main axis → horizontal

Cross axis → vertical

When:

flex-direction: column;

the axes switch:

Main axis → vertical

Cross axis → horizontal

🤔 What does align-items do?

align-items controls how items are aligned on the cross axis.

For flex-direction: row, that means:

It controls vertical alignment.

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
    height: 200px;
    border: 2px solid #333;
}

.item {
    width: 70px;
    height: 70px;
    background: steelblue;
    color: white;
}

We’ll only change align-items.

1️⃣ stretch (Default)
.container {
    align-items: stretch;
}

If items don’t have a height, they stretch to fill the container.

2️⃣ flex-start
.container {
    align-items: flex-start;
}

Items align to the top.

3️⃣ center ⭐ Most Important
.container {
    align-items: center;
}

Items align to the vertical center.

4️⃣ flex-end
.container {
    align-items: flex-end;
}

Items align to the bottom.

5️⃣ baseline

This aligns items based on their text baseline.

Example
<div class="container">
    <div class="small">Small</div>
    <div class="big">Big Text</div>
</div>
.container {
    display: flex;
    align-items: baseline;
}

.small {
    font-size: 16px;
}

.big {
    font-size: 40px;
}

⭐ Perfect Centering (Most Important)

To center items horizontally and vertically:

.container {
    display: flex;
    justify-content: center;
    align-items: center;
}

This is the famous Flexbox centering trick.

💼 Real-World Use Cases
Center Logo and Menu
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
Center Button Text
.button {
    display: flex;
    justify-content: center;
    align-items: center;
}
Center Loading Spinner
.loader {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
⚠️ Common Beginner Mistakes
❌ Mistake 1: Using align-items without Flexbox
.container {
    align-items: center;
}

Nothing happens.

✅ Correct:

.container {
    display: flex;
    align-items: center;
}
❌ Mistake 2: Expecting Horizontal Centering
align-items: center;

This centers vertically when flex-direction: row.

For horizontal centering, use:

justify-content: center;
❌ Mistake 3: Forgetting Container Height

If the container has no height, vertical centering may not be noticeable.