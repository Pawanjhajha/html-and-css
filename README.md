# html-and-css
Lesson 18: text-align

🤔 What is text-align?

text-align controls how inline content (like text) is aligned inside an element.

Think of it as deciding where the text sits inside its box.

🌍 Real-Life Analogy

Imagine a classroom whiteboard.

You can write:

Left
Hello Students
Center
        Hello Students
Right
                    Hello Students

The whiteboard doesn't move.

Only the writing moves.

👉 That's exactly how text-align works.

🧠 Browser Thinking

HTML

<h1>Welcome</h1>

CSS

h1 {
    text-align: center;
}

Browser:

Find the <h1>

↓

Find its content

↓

Move the text to the center

↓

Done

Notice:

The <h1> element stays where it is.

Only its text is centered.

1️⃣ text-align: left
p {
    text-align: left;
}

Result:

Hello CSS
Learning CSS
Frontend

This is the default in left-to-right languages like English.

2️⃣ text-align: center
h1 {
    text-align: center;
}

Result:

        Welcome

Very common for:

Website titles
Hero sections
Buttons (their text)
Cards
3️⃣ text-align: right
p {
    text-align: right;
}

Result:

               Hello CSS

Useful in some designs and in right-to-left languages.

4️⃣ text-align: justify
p {
    text-align: justify;
}

The browser adjusts the spacing between words so that both the left and right edges of each line line up.

Example:

Without justify:

CSS makes websites beautiful and
easy to use for everyone.

With justify (conceptually):

CSS  makes  websites beautiful and
easy  to  use  for everyone.

This creates clean paragraph edges, similar to newspapers and books.

Visual Comparison
LEFT

Hello CSS
Learning CSS
Frontend


CENTER

     Hello CSS
   Learning CSS
     Frontend


RIGHT

          Hello CSS
       Learning CSS
          Frontend
🎯 Where Should You Use Each?
Value	Best Use
left	Paragraphs, articles, blogs
center	Headings, hero sections, cards
right	Special layouts, RTL content
justify	Long articles, newspapers, books
💼 Industry Best Practices

Most websites use:

body {
    text-align: left;
}

For hero sections:

.hero {
    text-align: center;
}

For blog content:

.article p {
    text-align: left;
}

or sometimes:

.article p {
    text-align: justify;
}
⚠️ Common Beginner Mistakes
❌ Mistake 1

Many beginners think:

.box {
    text-align: center;
}

will move the entire box to the center.

It does not.

It only centers the text inside the box.

Example:

<div class="box">
    Hello
</div>
.box {
    width: 300px;
    border: 2px solid black;
    text-align: center;
}

Result:

+------------------------+
|         Hello          |
+------------------------+

The box stays in the same place.

Only "Hello" is centered inside it.

❌ Mistake 2

Using justify for very short text.

Example:

Hello World

There's nothing meaningful to justify.

justify works best with long paragraphs.

❌ Mistake 3

Centering everything.

body {
    text-align: center;
}

This makes every paragraph, heading, and button centered, which often hurts readability.

Use centering only where it improves the design.