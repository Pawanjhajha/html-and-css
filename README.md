# html-and-css
Module 6: CSS Grid
🎓 Lesson 55: grid-template-columns

🤔 What is grid-template-columns?

grid-template-columns tells the browser:

"How many columns should I create, and how wide should each column be?"

Without it:

+---------+
| Item 1  |
+---------+
| Item 2  |
+---------+
| Item 3  |
+---------+

With it:

+---------+---------+---------+
| Item 1  | Item 2  | Item 3  |
+---------+---------+---------+

🌍 Real-Life Analogy

Imagine you're building a bookshelf.

Without shelves:

Books
Books
Books
Books

With 3 shelves:

+-------+-------+-------+
| Book1 | Book2 | Book3 |
+-------+-------+-------+
| Book4 | Book5 | Book6 |
+-------+-------+-------+

The shelves are your grid columns.

🧠 Browser Thinking

When the browser sees:

.container{
    display:grid;
    grid-template-columns: 200px 200px 200px;
}

It thinks:

Create 3 columns.
First column → 200px.
Second column → 200px.
Third column → 200px.
Place items from left to right.
When the row is full, move to the next row.

1️⃣ Fixed Width Columns (px)
HTML
<div class="container">
    <div class="box">1</div>
    <div class="box">2</div>
    <div class="box">3</div>
    <div class="box">4</div>
    <div class="box">5</div>
    <div class="box">6</div>
</div>
CSS
.container{
    display:grid;
    grid-template-columns:200px 200px 200px;
    gap:10px;
}

.box{
    background:lightblue;
    padding:20px;
    text-align:center;
}
Output
+------+ +------+ +------+
|  1   | |  2   | |  3   |
+------+ +------+ +------+

+------+ +------+ +------+
|  4   | |  5   | |  6   |
+------+ +------+ +------+

2️⃣ Using the fr Unit

fr means fraction of available space.

.container{
    display:grid;
    grid-template-columns:1fr 1fr 1fr;
}

Each column gets an equal share of the available width.

If the container is 900px wide:

900px

1fr | 1fr | 1fr

300 | 300 | 300

3️⃣ Different Fractions
grid-template-columns:1fr 2fr 1fr;

Ratio:

1 : 2 : 1

If the container width is 800px:

4️⃣ Percentage Columns
grid-template-columns:30% 40% 30%;

If the container is 1000px:

5️⃣ repeat() Function

Instead of writing:

grid-template-columns:1fr 1fr 1fr 1fr;

Write:

grid-template-columns:repeat(4,1fr);

It means:

Create 4 columns.
Each gets 1fr.

Much cleaner and easier to read.

💼 Real-World Examples
🛒 Product Grid
grid-template-columns:repeat(4,1fr);
+----+----+----+----+
| P1 | P2 | P3 | P4 |
+----+----+----+----+
| P5 | P6 | P7 | P8 |
+----+----+----+----+
📊 Dashboard
grid-template-columns:250px 1fr;
+----------+----------------------+
| Sidebar  |       Content        |
+----------+----------------------+

Sidebar is fixed.

Content uses the remaining space.

📰 Blog Layout
grid-template-columns:2fr 1fr;
+------------------+---------+
| Main Content     | Sidebar |
+------------------+---------+

The article area is wider than the sidebar.

⚠️ Common Beginner Mistakes
❌ Mistake 1

Forgetting:

display:grid;

Without it, grid-template-columns has no effect.

❌ Mistake 2

Using too many fixed widths.

grid-template-columns:400px 400px 400px;

On small screens, this causes horizontal scrolling.

Prefer fr units for responsive layouts.

❌ Mistake 3

Confusing fr with %.

% uses a percentage of the container.
fr shares the remaining available space