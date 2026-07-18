Lesson 41: z-index

What is z-index?

Think of a webpage as having three dimensions:

X-axis → Left ↔ Right
Y-axis → Top ↕ Bottom
Z-axis → Front ↔ Back

z-index controls the Z-axis.

It decides:

Which element appears in front and which appears behind.

🌍 Real-Life Analogy

Imagine three books stacked on a table.

Top Book
────────────

Middle Book
────────────

Bottom Book
────────────

The top book is visible because it is above the others.

z-index works exactly like this.

🧠 Browser Thinking

HTML

<div class="red"></div>
<div class="blue"></div>

CSS

.red {
    position: absolute;
    z-index: 1;
}

.blue {
    position: absolute;
    z-index: 2;
}

Browser:

Compare z-index

↓

Blue = 2

Red = 1

↓

Blue appears above Red

📌 Syntax
.box {
    z-index: 10;
}

Higher number = closer to the user.

Example 1

HTML

<div class="red"></div>
<div class="blue"></div>

CSS

.red {
    width: 150px;
    height: 150px;

    background: red;

    position: absolute;

    top: 40px;
    left: 40px;

    z-index: 1;
}

.blue {
    width: 150px;
    height: 150px;

    background: blue;

    position: absolute;

    top: 80px;
    left: 80px;

    z-index: 2;
}

Result:

🟦
  🟥

The blue box appears above the red box because:

z-index: 2;

is greater than:

z-index: 1;
Example 2

Swap the values:

.red {
    z-index: 5;
}

.blue {
    z-index: 1;
}

Now:

🟥
  🟦

The red box appears on top.

🎯 Important Rule

z-index only works on positioned elements.

That means the element should usually have one of these:

position: relative;
position: absolute;
position: fixed;
position: sticky;

⚠️ With position: static (the default), z-index usually has no effect.

🎯 Summary Table
z-index	Result
0	Default stacking level
1	Above 0
10	Above 1
100	Above 10
999	Very high priority
💼 Industry Best Practices
Modal Window
.modal {
    position: fixed;
    z-index: 1000;
}

The modal appears above the page.

Dropdown Menu
.dropdown {
    position: absolute;
    z-index: 100;
}

The dropdown appears above other content.

Tooltip
.tooltip {
    position: absolute;
    z-index: 999;
}

Tooltips should appear above buttons and cards.

⚠️ Common Beginner Mistakes
❌ Mistake 1

Using z-index without positioning.

.box {
    z-index: 10;
}

Nothing may happen.

✅ Fix:

.box {
    position: relative;
    z-index: 10;
}
❌ Mistake 2

Using huge values everywhere.

z-index: 999999999;

Avoid unnecessary large numbers.

Choose a simple, organized scale, for example:

Header → 10
Dropdown → 100
Modal → 1000
❌ Mistake 3

Changing z-index when the elements don't overlap.

If elements never overlap, changing z-index won't make any visible difference.

🧠 Memory Trick

Imagine people standing in a line for a photo.

Front Row   😊

Middle Row  😊

Back Row    😊

The person in the front row is easiest to see.

A higher z-index moves an element to the "front row."