# html-and-css
Lesson 50: align-self
What is align-self?

align-self allows one specific flex item to have a different alignment from the other items.

Think of it like this:

align-items → rule for all children

align-self → special rule for one child

🌍 Real-Life Analogy

Imagine 3 students standing in a line.

All students stand in the center.

One student raises his hand and stands at the top.

That one student is using align-self.

🧠 Parent Alignment
HTML
<div class="container">
  <div class="item">1</div>
  <div class="item special">2</div>
  <div class="item">3</div>
</div>
CSS
.container {
  display: flex;
  align-items: center;
  height: 200px;
}

.item {
  width: 70px;
  height: 70px;
  background: steelblue;
  color: white;
}

All items are centered vertically.

1️⃣ align-self: flex-start
.special {
  align-self: flex-start;
}

Result:


Item 2 moves to the top, while the others stay centered.

2️⃣ align-self: center
.special {
  align-self: center;
}

Result:


Item 2 stays centered.

3️⃣ align-self: flex-end
.special {
  align-self: flex-end;
}

Result:


Item 2 moves to the bottom.

4️⃣ align-self: stretch

Remove the height from the special item:

.special {
  height: auto;
  align-self: stretch;
}

Result:

Item 2 stretches to fill the container height.

💼 Real-World Use Cases
Highlight One Card
.featured {
  align-self: flex-start;
}
Push One Button Down
.buy-btn {
  align-self: flex-end;
}
Stretch a Sidebar
.sidebar {
  align-self: stretch;
}
⚠️ Common Beginner Mistakes
❌ Mistake 1: Using align-self on the Parent
.container {
  align-self: center; /* Wrong */
}

align-self is for items, not containers.

❌ Mistake 2: Expecting Horizontal Movement

With flex-direction: row, align-self moves items vertically.

Use justify-content for horizontal movement.

❌ Mistake 3: stretch Not Working

If the item already has a fixed height:

.item {
  height: 70px;
}

stretch cannot stretch it.

Remove the fixed height.