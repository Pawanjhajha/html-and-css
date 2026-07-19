# html-and-css
Lesson 42: float

What is float?

float moves an element to the left or right side of its container, and other content flows around it.

Think of a newspaper.

The image sits on the left, and the text wraps around it.

That's the original purpose of float

Real-Life Analogy

Imagine putting a stone in a stream.

The water flows around the stone.

Similarly, when an element is floated, text flows around it.

🧠 Browser Thinking

HTML

<img class="photo" src="photo.jpg">
<p>Long text...</p>

CSS

.photo {
    float: left;
}

Browser:

Place the image.

Move it to the left edge.

Allow text to wrap around it.

Float Left
float: left;
Float Right
float: right;
No Float
float: none;
1️⃣ float: left
.box {
    float: left;
}