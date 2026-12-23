[← Recursion Guide](../README.md) | [← Previous: Writing Recursive Functions](02-Writing-Recursive-Functions.md) | [Next: Recursion or Iteration →](04-Recursion-or-Iteration.md)

# Branching and Memoization

`Factorial` makes one recursive call per level, which is **linear recursion**. A function that can make several is using **tree recursion**, because a drawing of its calls branches like a tree. Branching is powerful, but it can repeat the same work an enormous number of times.

## When branching repeats work

In the **Fibonacci sequence** (0, 1, 1, 2, 3, 5, 8, ...), each number is the sum of the two before it:

```csharp
static long Fib(int n)
{
    if (n < 2) return n;               // Base cases: 0 and 1
    return Fib(n - 1) + Fib(n - 2);
}

Console.WriteLine(Fib(30)); // 832040
```

This is correct, but look at the calls made by `Fib(5)`:

```mermaid
graph TD
    A["Fib(5)"] --> B["Fib(4)"]
    A --> C["Fib(3)"]
    B --> D["Fib(3)"]
    B --> E["Fib(2)"]
    C --> F["Fib(2)"]
    C --> G["Fib(1)"]
    D --> H["Fib(2)"]
    D --> I["Fib(1)"]
    E --> J["Fib(1)"]
    E --> K["Fib(0)"]
    F --> L["Fib(1)"]
    F --> M["Fib(0)"]
    H --> N["Fib(1)"]
    H --> O["Fib(0)"]
```

`Fib(3)` is worked out twice and `Fib(2)` three times, from scratch each time. These are **overlapping subproblems**: different branches need the same answer, but don't share it.

The number of calls grows **exponentially**, meaning that it is multiplied by a roughly constant factor (here about 1.6) each time `n` goes up by 1. `Fib(5)` takes 15 calls. `Fib(30)` takes about 2.7 million, and `Fib(50)` about 41 billion.

The stack is not the problem. `Fib(50)` is never more than 50 calls deep. It runs out of *time*, not stack space.

## Memoization

**Memoization** means storing each result the first time it is computed, and reusing it after that. (The word comes from "memo", as in a note to yourself. It is not a misspelling of "memorization".)

```csharp
static long FibMemo(int n, Dictionary<int, long> memo)
{
    if (n < 2) return n;
    if (memo.TryGetValue(n, out long known)) return known;  // Already solved

    long result = FibMemo(n - 1, memo) + FibMemo(n - 2, memo);
    memo[n] = result;                                       // Save for later
    return result;
}

Console.WriteLine(FibMemo(50, new Dictionary<int, long>())); // 12586269025
```

Now each value of `n` from 2 up is computed only once, and any repeat is a quick lookup:

| `n` | Calls without memoization | Calls with memoization |
| --- | --- | --- |
| 5 | 15 | 9 |
| 30 | 2,692,537 | 59 |
| 50 | 40,730,022,147 | 99 |

The memoized counts include every call, even those that return at once from a base case or a lookup. That is why `n = 5` takes 9 calls although only four values (2, 3, 4, and 5) are computed. The count now grows in line with `n` instead of exponentially.

The price is memory for the stored results. The depth is unchanged, so memoization doesn't prevent a stack overflow.

Memoization is safe when a function's result depends only on its inputs and it has no side effects, such as writing to a file. It is the recursive form of **dynamic programming**, the general technique of solving each overlapping subproblem once and reusing its answer.

## When memoization doesn't help

Memoization only helps when branches overlap. Many branching functions never solve the same subproblem twice:

- **Folder tree:** each folder has one parent, so it is visited exactly once. There is nothing to reuse.
- **Merge sort:** it splits a list in half, sorts each half recursively, and merges the two sorted halves. The halves are separate pieces of the list, so the work doesn't overlap.
- **Listing every subset of a set:** each item is either in or out, so every item adds a two-way branch. No branch repeats another.

The first two are efficient. The third is still exponential: a set of $n$ items has $2^n$ subsets, so each extra item doubles the work. The *output* itself is that large, and no technique can list it in fewer steps. So a lack of overlap doesn't mean that a function is fast. It means that memoization won't make it faster.

Merge sort is an example of **divide and conquer**: split a problem into *independent* parts, solve each one, and combine the answers. Overlapping subproblems are what separate it from dynamic programming.

To check your own function, draw the first few levels of its call tree. If the same input keeps appearing, memoize. If every input is different, look at how fast the tree itself grows.
