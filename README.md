# html-and-css
Lesson 16: font-weight

Rule to remember forever:

font-size changes how BIG the text is.

font-weight changes how THICK the text is.

Many beginners confuse these two, so keep that difference clear in your mind.


What is font-weight?

font-weight controls how thick or thin the letters appear.

Example:

h1 {
    font-weight: bold;
}

The browser makes the text thicker.

🧠 Browser Thinking

HTML

<h1>Welcome</h1>

CSS

h1 {
    font-weight: bold;
}

Browser:

Find <h1>

↓

Read font-weight

↓

Value = bold

↓

Display thicker letters
Keyword Values
normal
p {
    font-weight: normal;
}

This is the default weight for most text.

bold
h1 {
    font-weight: bold;
}

Makes the text thicker.

Numeric Values

CSS also allows numbers.

font-weight: 100;
font-weight: 200;
font-weight: 300;

...

font-weight: 900;

Think of it like this:

Weight	Meaning
100	Very Thin
200	Extra Light
300	Light
400	Normal
500	Medium
600	Semi Bold
700	Bold
800	Extra Bold
900	Black / Very Bold
Easy Way to Remember
100  → Very Thin

400  → Normal

700  → Bold

900  → Very Thick

You don't have to memorize all values today.

Just remember:

400 = Normal
700 = Bold