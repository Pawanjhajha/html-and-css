# html-and-css
Lesson 11: vh and vw

First, what is a Viewport?

A viewport is the visible area of your browser window.

Imagine your browser is like a photo frame.

Everything you can see inside the frame is the viewport.

+--------------------------------------+
|                                      |
|                                      |
|        Browser Window                |
|                                      |
|                                      |
+--------------------------------------+

The visible area = Viewport.

Real-Life Analogy

Imagine you're watching a movie on:

Mobile
Laptop
Desktop
TV

The movie is the same.

Only the screen size changes.

CSS vh and vw work based on the screen (viewport).

What is vw?

vw means:

Viewport Width

Golden Rule
100vw = Full browser width

That means:

50vw = Half browser width

25vw = Quarter browser width

75vw = Three-fourths browser width
🧠 Browser Thinking

CSS

.box {

    width: 50vw;
}

Browser asks:

Current browser width?

↓

1200px

↓

50%

↓

600px

If you resize the browser to:

800px

Now:

50%

↓

400px

The box automatically resizes.

Example
<div class="box">

    Hello

</div>
.box {

    width: 50vw;

    border: 2px solid black;
}

If your browser is:

1000px

Then:

50vw

=

500px
 What is vh?

vh means:

Viewport Height

Golden Rule
100vh = Full browser height

Examples:

100vh = Full height

50vh = Half height

25vh = Quarter height
Example
.hero {

    height: 100vh;
}

Browser thinks:

Browser height?

↓

900px

↓

100%

↓

900px

The hero section fills the whole screen.

Example 2
.hero {

    width: 100vw;

    height: 100vh;

    background-color: navy;
}

Result:

Entire Screen

+--------------------------------------+
|                                      |
|                                      |
|            HERO SECTION              |
|                                      |
|                                      |
+--------------------------------------+

Difference Between % and vw

Many beginners confuse these.

Suppose:

.parent {

    width: 500px;
}

Child:

.child {

    width: 50%;
}

Question:

50% of what?

Answer:

50% of parent

=

250px

Now:

.child {

    width: 50vw;
}

Question:

50vw of what?

Answer:

50% of browser width

Not the parent.

Common Beginner Mistakes
Mistake 1
height: 100%;

Many people expect this to fill the screen.

Usually it doesn't.

Because:

100%

↓

100% of parent

↓

Parent has no height

↓

Nothing happens

Instead:

height: 100vh;

This fills the viewport.


Mistake 2

Using:

width: 100vw;

inside layouts that already fit the page.

Sometimes this creates horizontal scrolling, because 100vw includes the width taken by the vertical scrollbar in many browsers.

In many cases:

width: 100%;

is the better choice inside a container.

Use 100vw when you intentionally want something to span the entire viewport.