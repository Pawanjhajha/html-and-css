# html-and-css
Lesson 31: box-shadow

What is box-shadow?

box-shadow adds a shadow around an HTML element.

Without shadow:

+--------------+
|   Card       |
+--------------+

With shadow:

   ░░░░░░░░░
+--------------+
|   Card       |
+--------------+
  ░░░░░░░░░░

The shadow makes the card look like it's floating above the page.

Syntax
box-shadow: offset-x offset-y blur-radius color;

Example:

box-shadow: 0 4px 10px gray;

1️⃣ Horizontal Offset (offset-x)

Moves the shadow left or right.

box-shadow: 10px 0 10px gray;

➡️ Shadow moves right.

box-shadow: -10px 0 10px gray;

⬅️ Shadow moves left.

2️⃣ Vertical Offset (offset-y)

Moves the shadow up or down.

box-shadow: 0 10px 10px gray;

⬇️ Shadow moves down.

box-shadow: 0 -10px 10px gray;

⬆️ Shadow moves up.

3️⃣ Blur Radius

Controls how soft the shadow looks.

Small blur:

box-shadow: 0 4px 2px gray;

Sharp shadow.

Large blur:

box-shadow: 0 4px 20px gray;

Soft shadow.

4️⃣ Color

Choose any valid CSS color.

box-shadow: 0 4px 10px black;
box-shadow: 0 4px 10px rgba(0,0,0,0.3);

Professional websites often use rgba() because it creates softer, transparent shadows.

🎯 Complete Example
.card {
    box-shadow: 0 6px 15px rgba(0,0,0,0.2);
}

Meaning:

Horizontal = 0
Vertical = 6px
Blur = 15px
Color = transparent black
Multiple Shadows

You can add more than one shadow by separating them with commas.

.card {
    box-shadow:
        0 2px 5px rgba(0,0,0,0.2),
        0 10px 20px rgba(0,0,0,0.1);
}

This creates a richer, more realistic effect.

Inner Shadow (inset)

Normally, shadows appear outside the element.

To place the shadow inside:

.card {
    box-shadow: inset 0 2px 5px gray;
}

Useful for input fields and pressed buttons.