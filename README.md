# html-and-css
Lesson 17: line-height

🤔 What is line-height?

line-height controls the vertical space between lines of text.

It does not change the font size.

It only changes the space between one line and the next.

🌍 Real-Life Analogy

Imagine writing in a notebook.

Without enough spacing
Hello World
Learning CSS
Frontend Development

Everything feels cramped.

Now imagine leaving one blank line between each line.

Hello World

Learning CSS

Frontend Development

Much easier to read.

That's exactly what line-height does.

Example Without line-height

HTML

<p>
CSS is used to style web pages.
It makes websites beautiful and responsive.
Learning CSS takes practice.
</p>

CSS

p {
    font-size: 18px;
}

Result:

CSS is used to style web pages.
It makes websites beautiful.
Learning CSS takes practice.

The lines are close together.

Example With line-height
p {
    font-size: 18px;
    line-height: 32px;
}

Result:

CSS is used to style web pages.

It makes websites beautiful.

Learning CSS takes practice.

Notice how the paragraph becomes much easier to read.

Using a Number ⭐ (Recommended)
p {
    line-height: 1.5;
}

This means:

Line Height

=

1.5 × Font Size

If:

font-size: 20px;

Then:

1.5 × 20

=

30px

This scales automatically if the font size changes.


💼 Industry Best Practice

Most websites use:

p {
    line-height: 1.5;
}

or

p {
    line-height: 1.6;
}

This provides comfortable reading for paragraphs.