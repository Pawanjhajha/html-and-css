# html-and-css
📚 Module 6: CSS Grid
🎓 Lesson 58: The fr (Fraction) Unit

🤔 What is fr?

fr stands for Fraction.

It tells the browser:

"Divide the available space into equal parts."

Instead of saying:

width: 33%;

You can simply write:

grid-template-columns: 1fr 1fr 1fr;

🌍 Real-Life Analogy

Imagine a pizza 🍕

You have 8 slices.

Example 1

Three friends divide it equally.

Friend A = 1 part
Friend B = 1 part
Friend C = 1 part

CSS:

grid-template-columns: 1fr 1fr 1fr;

Everyone gets the same amount.

Example 2
Friend A = 1 part
Friend B = 2 parts
Friend C = 1 part

CSS:

grid-template-columns: 1fr 2fr 1fr;

Friend B gets twice as much pizza.

🧠 Browser Thinking

When the browser sees:

grid-template-columns: 1fr 2fr 1fr;

It thinks:

Count total fractions.
1 + 2 + 1 = 4 parts
Divide the available width into 4 equal parts.
Give:
First column → 1 part
Second column → 2 parts
Third column → 1 part

1️⃣ Equal Columns
.container{
    display:grid;
    grid-template-columns:1fr 1fr 1fr;
}

Suppose the container width is:

900px

Calculation:

900 ÷ 3 = 300px

2️⃣ Unequal Columns
grid-template-columns:1fr 2fr 1fr;

Container:

800px

Total parts:

1 + 2 + 1 = 4

Each part:

800 ÷ 4 = 200px

3️⃣ Mixing px and fr

This is extremely common.

grid-template-columns:250px 1fr;

Suppose container width:

1000px

Step 1

Fixed column:

250px

Remaining space:

1000 - 250 = 750px

The 1fr gets:

750px

Layout:

+---------+-------------------------+
| Sidebar |        Content          |
| 250px   |         750px           |
+---------+-------------------------+

4️⃣ Three-Column Dashboard
grid-template-columns:250px 2fr 1fr;

Container:

1250px

First:

250px fixed

Remaining:

1000px

Fractions:

2 + 1 = 3 parts

Each part:

1000 ÷ 3 ≈ 333px

📊 fr vs %

fr                                                                    %
Shares remaining space                                               Uses a percentage of the container
Works naturally with Grid                                            General CSS unit
Great for responsive layouts                                         Can cause overflow if percentages exceed 100%
Preferred in Grid                                                    Good for specific percentage layouts


⚠️ Common Beginner Mistakes
❌ Mistake 1

Thinking 1fr = 100px.

Wrong.

1fr depends on the available space.

❌ Mistake 2

Forgetting fixed widths are removed first.

250px 1fr

The browser gives:

250px to the first column.
The remaining space to 1fr.
❌ Mistake 3

Using % when fr is a better choice.

Professional Grid layouts usually prefer:

1fr
2fr
3fr

instead of complicated percentages.