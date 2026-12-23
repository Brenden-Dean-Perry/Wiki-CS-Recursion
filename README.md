# Recursion

**Recursion** is a way of solving a problem by reducing it to smaller versions of the same problem, until what remains is small enough to answer directly. In code, that usually means a function that calls itself.

## Start with something familiar

Suppose you want the total size of a folder. You add up its files, then add the size of each folder inside it. How do you find the size of an inner folder? The same way: add up its files, then add the size of each folder inside *it*.

The instructions refer to themselves, but they don't go in circles. Each step moves to a folder deeper in the tree, and eventually you reach folders with no subfolders. Those need no further steps.

## The problem it solves

Nested loops work well when you know how many levels there are. A folder tree has no fixed number: it can be two levels deep or twenty.

Take this small tree, where each number is the size of the files directly inside that folder:

```text
root (100)
├── photos (500)
│   ├── 2025 (200)
│   └── 2026 (300)
└── notes (50)

Total: 100 + 500 + 200 + 300 + 50 = 1150
```

**Before:** with nested loops, each extra level needs another loop, and anything deeper than the last loop is missed.

```csharp
// Folder(size of its own files, its subfolders)
var photos = new Folder(500, [new Folder(200, []), new Folder(300, [])]);
var notes = new Folder(50, []);
var root = new Folder(100, [photos, notes]);

long total = root.FileBytes;
foreach (var child in root.Subfolders)
{
    total += child.FileBytes;
    foreach (var grandchild in child.Subfolders)
        total += grandchild.FileBytes; // Great-grandchildren are ignored
}
Console.WriteLine(total); // 1150

record Folder(long FileBytes, Folder[] Subfolders);
```

**After:** one function handles any depth, because it applies the same rule at every level.

```csharp
// Uses Folder and root from the example above
static long TotalSize(Folder folder)
{
    long total = folder.FileBytes;      // This folder's own files
    foreach (var sub in folder.Subfolders)
        total += TotalSize(sub);        // Everything inside each subfolder
    return total;
}

Console.WriteLine(TotalSize(root)); // 1150
```

Both give the right answer for this small tree. Only the second still does when someone adds another level. (A single loop can also handle any depth if it keeps its own list of folders to visit. [Recursion or Iteration](docs/04-Recursion-or-Iteration.md#converting-branching-recursion-to-a-loop) shows how.)

## Where it came from

Recursion was a mathematical idea before it was a programming one. In the late 1800s, mathematicians such as Richard Dedekind and Giuseppe Peano used it to define arithmetic: state the result for the first number, then define each later result from the one before it. This describes infinitely many cases with a finite set of rules.

Programming languages adopted it around 1960, notably in Lisp and ALGOL 60. It suited data that contains smaller data of the same kind, such as nested lists and expressions.

## A first example

The **factorial** of a whole number $n$, written $n!$, is the product of every whole number from 1 to $n$. For example, $4! = 4 \times 3 \times 2 \times 1 = 24$. Since $3 \times 2 \times 1$ is just $3!$, factorial can be defined using itself:

$$
n! =
\begin{cases}
1 & \text{if } n = 0 \\
n \times (n - 1)! & \text{if } n > 0
\end{cases}
$$

In words: the factorial of 0 is 1, and the factorial of any larger number is that number times the factorial of the number before it. The code says the same thing:

```csharp
static long Factorial(int n)
{
    ArgumentOutOfRangeException.ThrowIfNegative(n);

    if (n == 0) return 1;         // Base case
    return n * Factorial(n - 1);  // Recursive case
}

Console.WriteLine(Factorial(4)); // 24
```

It has the three parts that every correct recursive function needs:

| Part | Meaning | In `Factorial` |
| --- | --- | --- |
| **Base case** | An input answered directly, with no further recursion | `n == 0` returns `1` |
| **Recursive case** | An input answered using the result for a smaller input | `n * Factorial(n - 1)` |
| **Progress** | Every recursive call moves closer to a base case | `n - 1` is closer to `0` than `n` is |

The check for negative numbers protects the third part. Starting at `-1` and subtracting would move *away* from 0.

There is also an upper limit, which comes from the number type rather than from recursion. `20!` is the largest factorial that fits in a `long`. Beyond that, C# by default gives a wrong number without any error, so use `BigInteger` for larger values.

A function that calls itself is **directly recursive**. If `A` calls `B` and `B` calls `A`, they are **mutually recursive**. The same three parts apply to the pair.

## Guide

Read the first two pages in order. The last two are optional, and useful once you start writing recursive code of your own.

1. **[How Recursion Runs](docs/01-How-Recursion-Runs.md):** the call stack, a full trace, and what causes a stack overflow
2. **[Writing Recursive Functions](docs/02-Writing-Recursive-Functions.md):** a method for designing them, and the mistakes to watch for
3. **[Branching and Memoization](docs/03-Branching-and-Memoization.md)** (optional): why some recursive functions are very slow, and how to fix them
4. **[Recursion or Iteration](docs/04-Recursion-or-Iteration.md)** (optional): how to choose, and how to convert one to the other
