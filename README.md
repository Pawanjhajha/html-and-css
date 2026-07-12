# html-and-css
Lesson 13: box-sizing

* {
    box-sizing: border-box;
}

Suppose you write:

.card {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
}

Most beginners think:

Total Width = 300px

❌ Wrong.

The browser calculates:

Content = 300px

Left Padding  = 20px
Right Padding = 20px

Left Border   = 2px
Right Border  = 2px

Total Width

300
+20
+20
+2
+2

= 344px

Why?

Because the default box-sizing is:

box-sizing: content-box;

Real-Life Analogy

Imagine your boss says:

"Build me a cupboard exactly 300 cm wide."

You build it.

Then you add:

2 cm wood on the left
2 cm wood on the right
20 cm foam inside
20 cm foam inside

Now the cupboard becomes wider than 300 cm.

Your boss says:

"I asked for 300 cm, not 344 cm!"

This is exactly what happens with content-box.

📖 What is content-box?

This is the default behavior in CSS.

Browser thinking:

width

↓

Only the content

↓

Padding?

Add it.

↓

Border?

Add it.

↓

Final width becomes larger.
Example
.box {

    width: 300px;

    padding: 20px;

    border: 2px solid black;
}

Visual:

|<---------344px----------->|

+----------------------------+
| Border                     |
| +------------------------+ |
| | Padding                | |
| | +--------------------+ | |
| | | Content (300px)    | | |
| | +--------------------+ | |
| +------------------------+ |
+----------------------------+

Notice:

The content is 300px.

The entire box is 344px.

🤔 The Problem

Imagine you want three cards in one row.

Each card:

width: 300px;

You expect:

300 + 300 + 300

=

900px

But because of padding and border:

344 + 344 + 344

=

1032px

Oops!

The cards no longer fit.

💡 Solution: border-box
box-sizing: border-box;

This changes how the browser calculates width.

🧠 Browser Thinking
.box {

    width: 300px;

    padding: 20px;

    border: 2px solid black;

    box-sizing: border-box;
}

Browser:

Total width must be

300px

↓

Padding?

Keep it inside.

↓

Border?

Keep it inside.

↓

Reduce content size.

↓

Final width

300px
Visual
|<------300px------>|

+------------------+
| Border           |
| +--------------+ |
| | Padding      | |
| | +----------+ | |
| | | Content  | | |
| | +----------+ | |
| +--------------+ |
+------------------+

Now the whole box stays exactly 300px.

💼 Industry Standard

Almost every modern project starts with this:

* {
    box-sizing: border-box;
}
What is *?

The * is called the universal selector.

It means:

Select every element on the page.

Browser thinks:

h1 ?

Yes.

↓

box-sizing: border-box

-----------------

p ?

Yes.

↓

box-sizing: border-box

-----------------

button ?

Yes.

↓

box-sizing: border-box

-----------------

div ?

Yes.

↓

box-sizing: border-box

Everything gets the same rule.

Common Beginner Mistake

Many beginners write:

.card {

    width: 300px;

    padding: 20px;
}

Then they wonder:

"Why is my card overflowing?"

The reason is that the browser is still using content-box.

Adding:

box-sizing: border-box;

usually fixes this issue.