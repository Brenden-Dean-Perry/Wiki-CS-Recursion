[← Recursion Guide](../README.md) | [← Previous: Branching and Memoization](03-Branching-and-Memoization.md)

# Recursion or Iteration

**Iteration** means repeating work with a loop. Anything written with recursion can also be written with iteration, and the reverse, so the choice is about clarity and limits rather than what is possible.

## How to choose

| Situation | Usually better | Why |
| --- | --- | --- |
| Nested or branching data: folders, JSON, syntax trees | Recursion | The code has the same shape as the data |
| Problems that split into similar parts, such as merge sort | Recursion | Each part is handled by the same rule |
| Going through a flat sequence | Iteration | A loop is just as clear, and uses no extra stack |
| Depth could be very large, or is set by untrusted input | Iteration | Avoids a [stack overflow](01-How-Recursion-Runs.md#stack-overflow) |

In languages like C#, each recursive call also costs a little time, since a frame has to be set up and removed. This rarely matters unless the function does very little work and is called very often.

By these rules, `Factorial` is better as a loop. It is a good teaching example, not a good use of recursion.

## Converting linear recursion to a loop

When there is one recursive call per level, a loop with a running result is usually enough:

```csharp
static long FactorialLoop(int n)
{
    long result = 1;
    for (int i = 2; i <= n; i++)
        result *= i;
    return result;
}

Console.WriteLine(FactorialLoop(4)); // 24
```

There are no paused calls to remember, so it needs only one frame however large `n` is. That removes the stack limit, but not the number limit: above `20!`, the result no longer fits in a `long`.

## Converting branching recursion to a loop

With branching, something has to remember the branches not yet visited. In recursion, the call stack does that for you. In a loop, you keep your own **explicit stack**:

```csharp
static long TotalSize(Folder root)
{
    long total = 0;
    var pending = new Stack<Folder>();
    pending.Push(root);

    while (pending.Count > 0)
    {
        var folder = pending.Pop();
        total += folder.FileBytes;
        foreach (var sub in folder.Subfolders)
            pending.Push(sub);         // Instead of a recursive call
    }
    return total;
}

var photos = new Folder(500, [new Folder(200, []), new Folder(300, [])]);
Console.WriteLine(TotalSize(new Folder(100, [photos]))); // 1100

record Folder(long FileBytes, Folder[] Subfolders);
```

The `Stack<Folder>` lives on the **heap**, the much larger memory area used for objects, so deep nesting no longer risks a stack overflow. In exchange, the code is a little less direct than the [recursive version](../README.md#the-problem-it-solves).

The conversion is easy here because addition works in any order. If work must happen *after* the recursive calls return, the explicit stack also has to record how far each item has got.

## Tail recursion

A recursive call is a **tail call** when it is the very last thing the function does, with no work left for afterward.

```csharp
// Not a tail call: the multiplication happens after the call returns
static long Factorial(int n) => n == 0 ? 1 : n * Factorial(n - 1);

// Tail call: the result so far is passed along
static long FactorialTail(int n, long result = 1) =>
    n == 0 ? result : FactorialTail(n - 1, result * n);

Console.WriteLine(Factorial(4));     // 24
Console.WriteLine(FactorialTail(4)); // 24
```

The parameter that carries the result so far is called an **accumulator**. Compare how the two versions reach the answer:

```text
Factorial(4)                      FactorialTail(4, 1)
= 4 * Factorial(3)                = FactorialTail(3, 4)
= 4 * (3 * Factorial(2))          = FactorialTail(2, 12)
= 4 * (3 * (2 * Factorial(1)))    = FactorialTail(1, 24)
= 4 * (3 * (2 * (1 * 1)))         = FactorialTail(0, 24)
= 24                              = 24
```

On the left, unfinished multiplications pile up, and each needs a waiting frame. On the right, every multiplication is done *before* the next call, so nothing is left waiting. The last call already holds the full answer.

Since the caller in a tail call has nothing left to do, its frame is no longer needed, and a compiler can reuse it for the next call. This is **tail call optimization**. It makes the recursion run in constant stack space, just like a loop.

**Whether you get it depends on the language.** Scheme guarantees it. C# does not: the .NET runtime sometimes applies it in optimized builds, but you can't rely on it. In C#, if the depth could be large, write the loop yourself.
