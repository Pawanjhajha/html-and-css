
Problem

Suppose you have this HTML:

<h1>Welcome</h1>

<p>Pawan Kumar</p>

<p>Rahul Sharma</p>

<p>Aman Singh</p>

Now you want:

Pawan → Green
Rahul → Blue
Aman → Red

Can you do this with an element selector?

p {
    color: green;
}

❌ No.

Because this changes every paragraph.

Solution: Class Selector

A class is like giving an element a name or a label.

Imagine a classroom.

There are 50 students.

The teacher says:

"Everyone in the Cricket Team, come here."

Only students with the Cricket Team label move.

The class works the same way in CSS.

Step 1: Add a class in HTML

<p class="green-text">Pawan Kumar</p>

<p>Rahul Sharma</p>

<p>Aman Singh</p>

class="green-text"

This is just a label.

It doesn't change anything by itself.

Step 2: Use the class in CSS
.green-text {
    color: green;
}

⚠️ Notice the dot (.) before the class name.

The browser thinks:

"Find every element whose class is green-text and make its text green."

Result:

Pawan Kumar   ✅ Green

Rahul Sharma  ⚫ Default

Aman Singh    ⚫ Default

<p class="red-text">Apple</p>

<p class="blue-text">Sky</p>

<p class="green-text">Grass</p>

CSS

.red-text {
    color: red;
}

.blue-text {
    color: blue;
}

.green-text {
    color: green;
}

Output

Apple   🔴

Sky     🔵

Grass   🟢

Mini Challenge

Create this HTML:

<h1>My Fruits</h1>

<p class="apple">Apple</p>

<p class="banana">Banana</p>

<p class="grapes">Grapes</p>

<button class="buy-btn">Buy Now</button>

Write CSS so that:

Heading → Blue
Apple → Red
Banana → Golden/Yellow
Grapes → Purple
Button:
Green background
White text
Padding 10px 20px


Project 2: Student ID Card

Build a page like this:

+----------------------------+
|       Student Card         |
|                            |
| Name : Pawan Kumar         |
| Course : CSS               |
| Batch : 2026               |
|                            |
| [ Contact Student ]        |
+----------------------------+
HTML Requirements

Use:

<h1>
<p>
<button>

Add these classes:

class="student-card"

class="student-name"

class="student-course"

class="student-batch"

class="contact-btn"
CSS Requirements

Use class selectors for styling.

Suggested styles:

.student-card {
    border: 2px solid black;
    padding: 20px;
    width: 300px;
}

.student-name {
    color: blue;
}

.student-course {
    color: green;
}

.student-batch {
    color: purple;
}

.contact-btn {
    background-color: green;
    color: white;
    padding: 10px 20px;
}