# html-and-css
Module 6: CSS Grid
🎓 Lesson 56: grid-template-rows

🤔 What is grid-template-rows?

grid-template-rows tells the browser:

"How many rows should I create, and how tall should each row be?"

Just like grid-template-columns controls column width, grid-template-rows controls row height.

🌍 Real-Life Analogy

Imagine a building with floors.

+------------------------+
|      Floor 1 (100px)   |
+------------------------+
|      Floor 2 (200px)   |
+------------------------+
|      Floor 3 (150px)   |
+------------------------+

Each floor is like a row in CSS Grid.

grid-template-rows decides how tall each floor is.

🧠 Browser Thinking

When the browser sees:

.container {
    display: grid;
    grid-template-rows: 100px 200px;
}

It thinks:

Create the first row with 100px height.
Create the second row with 200px height.
Place items into those rows.

Output
+-----------+-----------+
|     1     |     2     | 100px
+-----------+-----------+

|           |           |
|     3     |     4     | 200px
|           |           |
+-----------+-----------+

Notice:

First row = 100px
Second row = 200px

2️⃣ auto
.container {
    grid-template-rows: auto auto;
}

auto means:

The row becomes as tall as its content.

Example:

+------------------+
| Small Text       |
+------------------+

+------------------+
| A lot of text... |
| More text...     |
| Even more...     |
+------------------+

The second row becomes taller automatically.

3️⃣ Using fr for Rows

Just like columns, rows can also use fr.

.container {
    height: 600px;
    grid-template-rows: 1fr 2fr 1fr;
}

Container height:

600px

Ratio:

1 : 2 : 1

Row                              Height
1fr                             150px
2fr                             300px
1fr                             150px

4️⃣ repeat() with Rows

Instead of writing:

grid-template-rows: 100px 100px 100px;

Write:

grid-template-rows: repeat(3, 100px);

This creates:

Row 1 → 100px
Row 2 → 100px
Row 3 → 100px

Cleaner and easier to maintain.

💼 Real-World Examples
📰 News Website
+----------------------+
| Header (100px)       |
+----------------------+
| Main Content         |
| (fills remaining)    |
+----------------------+
| Footer (80px)        |
+----------------------+
grid-template-rows: 100px 1fr 80px;
📊 Dashboard
+----------------------+
| Navbar (70px)        |
+----------------------+
| Content              |
|                      |
|                      |
+----------------------+
grid-template-rows: 70px 1fr;
🖼 Photo Gallery

All rows have equal height.

grid-template-rows: repeat(3, 200px);
⚠️ Common Beginner Mistakes
❌ Mistake 1

Using fr without giving the container a height.

.container {
    display: grid;
    grid-template-rows: 1fr 2fr;
}

The browser doesn't know how much vertical space to divide.

✅ Better:

.container {
    height: 500px;
    display: grid;
    grid-template-rows: 1fr 2fr;
}
❌ Mistake 2

Thinking rows affect column width.

Remember:

grid-template-columns → Width
grid-template-rows → Height
❌ Mistake 3

Forgetting display: grid.

Without it, row properties do nothing.