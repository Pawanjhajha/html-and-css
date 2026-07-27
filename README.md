# html-and-css
Module 6: CSS Grid
🎓 Lesson 60: grid-row
🤔 What is grid-row?

grid-row tells the browser:

"Which rows should this item occupy?"

Just like:

grid-column → Horizontal placement (left ↔ right)
grid-row → Vertical placement (top ↕ bottom)

🌍 Real-Life Analogy

Imagine an apartment building.

Floor 1
────────────
Floor 2
────────────
Floor 3
────────────
Floor 4

Normally, a family lives on one floor.

But imagine a luxury duplex apartment.

It occupies:

Floor 2
Floor 3

That's exactly what grid-row does.

🧠 Browser Thinking

When the browser sees:

.item{
    grid-row:1/3;
}

It thinks:

Start at Row Line 1
End at Row Line 3
Occupy everything in between.

Understanding Row Lines

Consider this Grid:

.container{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    grid-template-rows:100px 100px 100px;
}

Visual representation:

Row Line 1
────────────────────────

Row 1 (100px)

Row Line 2
────────────────────────

Row 2 (100px)

Row Line 3
────────────────────────

Row 3 (100px)

Row Line 4
────────────────────────

Notice:

3 rows
4 row lines

👉 Number of Row Lines = Number of Rows + 1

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
    grid-template-columns:repeat(2,1fr);
    grid-template-rows:100px 100px;
    gap:10px;
}

.box{
    background:lightblue;
    display:flex;
    justify-content:center;
    align-items:center;
}

.item1{
    grid-row:1/3;
}
Output
+---------+---------+
|         |    2    |
|    1    +---------+
|         |    4    |
+---------+---------+

Item 1 spans two rows.

Understanding grid-row

Syntax:

grid-row:start/end;

Example:

grid-row:2/4;

Means:

Row Line1

──────────

Row1

Row Line2

══════════  Start

Row2

Row Line3

Row3

Row Line4

══════════  End

The item occupies:

Row 2
Row 3

Using span

Instead of writing:

grid-row:1/3;

You can write:

grid-row:1/span 2;

Meaning:

Start at Row Line 1
Occupy 2 rows

Another example:

grid-row:2/span 2;

Starts at Row Line 2 and covers two rows.


Combining grid-column + grid-row

This is where Grid becomes powerful.

.item{
    grid-column:1/3;
    grid-row:1/3;
}

Result:

+----------------------+
|                      |
|        ITEM          |
|                      |
+----------------------+
|                      |
|                      |
+----------+-----------+

The item spans:

Two columns
Two rows

⚠️ Common Beginner Mistakes
❌ Mistake 1

Confusing row numbers with row lines.

Remember:

3 rows = 4 row lines

❌ Mistake 2

Using a row line that doesn't exist.

If you have:

grid-template-rows:100px 100px;

You only have:

Row Lines:

1
2
3

This is wrong:

grid-row:2/4;

There is no Row Line 4.

❌ Mistake 3

Forgetting that Grid automatically rearranges other items.

When one item spans multiple rows, the remaining items automatically move to available cells.