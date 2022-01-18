## Table of Contents

- [How do I prevent the snake from turning in on itself?](#How-do-I-prevent-the-snake-from-turning-in-on-itself?)
- [How can I change the speed of the snake without changing the fixed timestep?](#How-can-I-change-the-speed-of-the-snake-without-changing-the-fixed-timestep?)

---

### How do I prevent the snake from turning in on itself?

If the snake is moving left or right, then it should only be up to turn up or down, and vice versa. Otherwise, the snake is able to turn in on itself and the player instantly loses. This is a problem we forget to account for in the original tutorial but the solution is pretty simple. We just need to add some extra if statements to only allow the snake to change direction along the opposite axis.

```csharp
private void Update()
{
    // Only allow turning up or down while moving in the x-axis
    if (direction.x != 0f)
    {
        if (Input.GetKeyDown(KeyCode.W) || Input.GetKeyDown(KeyCode.UpArrow)) {
            direction = Vector2.up;
        } else if (Input.GetKeyDown(KeyCode.S) || Input.GetKeyDown(KeyCode.DownArrow)) {
            direction = Vector2.down;
        }
    }
    // Only allow turning left or right while moving in the y-axis
    else if (direction.y != 0f)
    {
        if (Input.GetKeyDown(KeyCode.D) || Input.GetKeyDown(KeyCode.RightArrow)) {
            direction = Vector2.right;
        } else if (Input.GetKeyDown(KeyCode.A) || Input.GetKeyDown(KeyCode.LeftArrow)) {
            direction = Vector2.left;
        }
    }
}
```

---

### How can I change the speed of the snake without changing the fixed timestep?