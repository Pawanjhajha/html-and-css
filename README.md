# html-and-css
we're going to learn Percentage (%), and this is where CSS starts becoming responsive.

What is %?

A percentage (%) means:

"Take a percentage of the parent element's size."

The important words are:

Parent Element

Everything in % depends on the parent.

Real-Life Analogy

Imagine your father gives you ₹100.

If someone says:

Take 50% of it.

How much do you get?

50% of ₹100 = ₹50

Now imagine your father gives you ₹1000.

50% of ₹1000 = ₹500

Notice something?

The percentage never changed.

The parent amount changed.

CSS works exactly the same way.

Parent and Child

Look at this HTML:

<div class="parent">

    <div class="child">
        Child Box
    </div>

</div>

Here:

Parent
 └── Child

The outer <div> is the parent.

The inner <div> is the child.

Browser Thinking

CSS:

.parent {
    width: 400px;
}

.child {
    width: 50%;
}

Browser thinks:

Parent width = 400px

↓

Child width = 50% of parent

↓

50% of 400

↓

200px

Result:

+------------------------+
| Parent (400px)         |
|  +----------+          |
|  | Child    |          |
|  +----------+          |
+------------------------+

Example 1

HTML

<div class="box">
    Hello
</div>

CSS

.box {
    width: 50%;
    border: 2px solid black;
}

Question:

50% of what?

Answer:

50% of the parent element.

If the parent is the entire page, the box becomes half the page width.

Why Do We Use %?

Suppose your laptop screen is:

1200px

You write:

width: 600px;

Looks good.

Now open it on a phone.

Phone width:

360px

Your box is still:

600px

Oops!

It becomes too wide.

Now use:

width: 80%;

Laptop:

80% of 1200

=

960px

Phone:

80% of 360

=

288px

Perfect!

The box automatically adjusts.

This is why % is used in responsive layouts.

Common Beginner Mistake

Many beginners think:

width: 50%;

means:

Half of the screen.

❌ Not always.

It means:

Half of the parent element.

Always ask yourself:

Who is the parent?

Professional developers often combine % with max-width.

Example:

.card {
    width: 90%;
    max-width: 400px;
}

Meaning:

On small screens → use 90%.
On large screens → never become wider than 400px.

We'll learn max-width later.

Mini Challenge

HTML

<div class="parent">

    <div class="child">

        CSS

    </div>

</div>

CSS

.parent {

    width: 500px;

    border: 2px solid black;

    padding: 20px;
}

.child {

    width: 50%;

    background-color: lightblue;
}

❓ Question:

What will be the width of .child?

Project 6: Responsive Profile Card
HTML
<div class="profile-card">

    <h1>Pawan Kumar</h1>

    <p>Full Stack Developer</p>

    <button>Contact</button>

</div>
CSS
.profile-card {

    width: 80%;

    border: 2px solid black;

    padding: 20px;

    max-width: 400px;
}

h1 {

    color: navy;
}

p {

    color: gray;
}

button {

    background-color: green;

    color: white;

    padding: 10px 20px;
}