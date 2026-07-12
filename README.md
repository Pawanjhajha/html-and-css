# html-and-css
Lesson 14: font-family

What is a Font?

Look at these words:

Hello World

Now imagine writing the same words in different handwriting styles.

Style 1

Hello World

Style 2

𝐇𝐞𝐥𝐥𝐨 𝐖𝐨𝐫𝐥𝐝

Style 3

𝑯𝒆𝒍𝒍𝒐 𝑾𝒐𝒓𝒍𝒅

The text is the same.

Only the style changes.

That style is called a font.

📖 What is font-family?

The font-family property tells the browser:

"Use this font to display the text."

Example:

h1 {
    font-family: Arial;
}

Browser thinks:

Find every <h1>

↓

Use Arial font

↓

Display the text
Example 1

HTML

<h1>Welcome to CSS</h1>

CSS

h1 {
    font-family: Arial;
}