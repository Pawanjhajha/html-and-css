# html-and-css
📚 Module 6: CSS Grid
🎓 Lesson 59: Grid Lines & grid-column

🤔 What are Grid Lines?

Every Grid has invisible lines.

These lines divide the grid into columns and rows.

Example:

Line 1     Line 2     Line 3     Line 4
   |          |          |          |
+---------+---------+---------+
|         |         |         |
| Column1 | Column2 | Column3 |
|         |         |         |
+---------+---------+---------+

Notice:

3 columns
4 vertical grid lines

👉 Number of Grid Lines = Number of Columns + 1

🌍 Real-Life Analogy

Imagine a road with milestones.

0 km      10 km      20 km      30 km
 |-----------|-----------|-----------|

The milestones are like Grid Lines.

You don't place something inside the road.

You place it between two milestones.

CSS Grid works exactly the same way.

🧠 Browser Thinking

When the browser sees:

.item{
    grid-column:1/3;
}

It thinks:

Start at Grid Line 1.
Stop at Grid Line 3.
Fill everything in between.

First Example
HTML
<div class="container">
    <div class="box item1">1</div>
    <div class="box">2</div>
    <div class="box">3</div>
    <div class="box">4</div>
</div>
CSS
.container{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
}

.box{
    background:lightblue;
    padding:30px;
    text-align:center;
}

.item1{
    grid-column:1/3;
}
Output
+-------------------+---------+
|        1          |    2    |
+-------------------+---------+

+---------+---------+---------+
|    3    |    4    |         |
+---------+---------+---------+

Item 1 covers the first two columns.

Understanding grid-column

Syntax:

grid-column:start/end;

Example:

grid-column:2/4;

Means:

Line1   Line2   Line3   Line4
  |       |       |       |
+-------+-------+-------+
|       | ITEM  | ITEM  |
+-------+-------+-------+

Starts at Line 2.

Ends at Line 4.

More Examples
Example 1
grid-column:1/2;

Result:

Uses only Column 1.

Example 2
grid-column:2/3;

Result:

Uses only Column 2.

Example 3
grid-column:3/4;

Result:

Uses only Column 3.

Example 4
grid-column:1/4;

Result:

+-------------------------------+
|             ITEM              |
+-------------------------------+

The item spans all three columns.

Using span

Instead of writing:

grid-column:1/3;

You can write:

grid-column:1/span 2;

Meaning:

Start at line 1.
Cover 2 columns.

Another example:

grid-column:2/span 2;

Starts at line 2.

Covers 2 columns.

⚠️ Common Beginner Mistakes
❌ Mistake 1

Using a line number that doesn't exist.

Example:

grid-template-columns:repeat(3,1fr);

Grid lines are:

1 2 3 4

This is wrong:

grid-column:2/5;

There is no Grid Line 5.

❌ Mistake 2

Confusing columns with lines.

Remember:

3 columns = 4 Grid Lines

❌ Mistake 3

Forgetting the slash.

Wrong:

grid-column:13;

Correct:

grid-column:1/3;