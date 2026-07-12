# html-and-css
Lesson 34: visibility

What is visibility?

The visibility property controls whether an element is visible or hidden, without removing it from the page layout.

Think of it like turning the lights off in a room.

The room is still there.
It still takes up space.
You just can't see inside it.

Real-Life Analogy

Imagine three chairs.

All visible
🪑 🪑 🪑
Middle chair is hidden
🪑     🪑

The middle chair is invisible, but its space is still reserved.

Middle chair removed (display: none)
🪑 🪑

Now there are only two chairs because the middle one is completely removed.

🧠 Browser Thinking

HTML

<div>A</div>
<div>B</div>
<div>C</div>

CSS

.second {
    visibility: hidden;
}

Browser:

Draw A

↓

Reserve space for B

↓

Hide B

↓

Draw C

The space for B remains.

Syntax
visibility: visible;

Default value.

visibility: hidden;

Hides the element but keeps its space.

Example

HTML

<div class="box">HTML</div>
<div class="box hidden">CSS</div>
<div class="box">JavaScript</div>

CSS

.hidden {
    visibility: hidden;
}

Output:

+------+ 
| HTML |
+------+

(Empty Space)

+------------+
| JavaScript |
+------------+

Notice the gap where CSS would have been.

visibility vs display

This is the most important part.

visibility: hidden
+-------+
| Box 1 |
+-------+

(Reserved Space)

+-------+
| Box 3 |
+-------+

The element is hidden, but its space stays.

display: none
+-------+
| Box 1 |
+-------+

+-------+
| Box 3 |
+-------+

The element is hidden and removed from the layout.

No space remains.

💼 Industry Best Practices
Temporarily Hide an Element
.loading {
    visibility: hidden;
}

Useful when you plan to show it again without changing the layout.

Remove an Element Completely
.popup {
    display: none;
}

Useful for menus, dialogs, or popups that shouldn't take up space.