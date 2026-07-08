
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