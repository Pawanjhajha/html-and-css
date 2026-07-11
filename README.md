# html-and-css
Why Was em Invented?

Let's say you're designing a website.

You write:

button {
    font-size: 16px;
}

Everything looks fine.

Later, your designer says:

"Make the button text larger."

You change it:

button {
    font-size: 24px;
}

Now look at this:

button {
    font-size: 24px;
    padding: 10px 20px;
}

The text got bigger.

But the padding stayed the same.

The button starts to look cramped.

+----------------+
| BIG TEXT       |
+----------------+

Wouldn't it be nice if the padding grew automatically when the text size increased?

That's exactly why em exists.

Real-Life Analogy

Imagine buying a T-shirt.

There are different sizes:

Small (S)
Medium (M)
Large (L)

Now imagine the sleeve length automatically changes based on the shirt size.

Bigger shirt → Bigger sleeves.

Smaller shirt → Smaller sleeves.

em works similarly.

It scales based on the font size.

What is em?

em is a relative unit.

It is based on the current font size.

The most important rule is:

⭐ Rule
1em = Current font size

Remember this.

Everything in today's lesson comes from this one rule.

Example 1
font-size: 16px;

Now:

1em = 16px

Therefore:

2em = 32px

0.5em = 8px
Example 2
font-size: 20px;

Now:

1em = 20px

2em = 40px

3em = 60px

Browser Thinking

HTML

<button>
    Login
</button>

CSS

button {

    font-size: 20px;

    padding: 1em;
}

Browser thinks:

Current font size?

↓

20px

↓

1em = 20px

↓

padding = 20px

Example 3
button {

    font-size: 30px;

    padding: 1em;
}

Now the browser thinks:

Font size = 30px

↓

1em = 30px

↓

Padding = 30px

Notice?

You didn't change the padding.

It changed automatically.

Why is this useful?

Compare these two buttons.

Using px
button {

    font-size: 30px;

    padding: 10px 20px;
}

Large text.

Small padding.

Looks unbalanced.

Using em
button {

    font-size: 30px;

    padding: 1em;
}

Large text.

Large padding.

Looks balanced.

em is not always based on 16px.

Many beginners think:

1em = 16px

❌ Wrong.

Correct answer:

1em = Current font size

If the font size changes,

em changes too.

Example
font-size: 40px;

Now:

1em = 40px

Not 16.