[← Recursion Guide](../README.md) | [Next: Writing Recursive Functions →](02-Writing-Recursive-Functions.md)

# How Recursion Runs

A function calling itself can look like it should overwrite its own variables. It doesn't, because each call gets its own separate copy of them.

## The call stack

When a function is called, the program sets aside a **stack frame**: a block of memory for that one call. It holds the call's parameters, its local variables, and the place to resume in the caller. (Compilers often keep some of these in processor registers, but the effect is the same.)

Frames live on the **call stack**. A call adds a frame to the top, and returning removes it. Like a stack of plates, only the top one is in use, and those below wait their turn.

Nothing here is special to recursion. A recursive call is an ordinary call that happens to have the same function as its target. `Factorial(4)` and `Factorial(3)` run the same code, but in different frames, each with its own `n`.

## A full trace

This is `Factorial` from the README, without its check for negative numbers, to keep the trace short:

```csharp
static long Factorial(int n)
{
    if (n == 0) return 1;
    return n * Factorial(n - 1);
}

Console.WriteLine(Factorial(3)); // 6
```

`Factorial(3)` can't multiply until it knows `Factorial(2)`, so it pauses. The same happens at each level:

```text
Factorial(3)                    waits to compute 3 * ?
  Factorial(2)                  waits to compute 2 * ?
    Factorial(1)                waits to compute 1 * ?
      Factorial(0)              base case, returns 1
    Factorial(1)                returns 1 * 1 = 1
  Factorial(2)                  returns 2 * 1 = 2
Factorial(3)                    returns 3 * 2 = 6
```

There are two phases:

- **Winding:** calls are made and frames pile up, until a base case is reached.
- **Unwinding:** calls return in reverse order, each finishing its paused work.

At the deepest point, four `Factorial` frames exist at once: `n` = 3, 2, 1, and 0.

## Before or after the call

Code placed before the recursive call runs while winding. Code placed after it runs while unwinding, so it happens in reverse order:

```csharp
static void Show(int n)
{
    if (n == 0) return;                // Base case: nothing to do
    Console.WriteLine($"before {n}");  // Runs while winding
    Show(n - 1);
    Console.WriteLine($"after {n}");   // Runs while unwinding
}

Show(2);
// before 2
// before 1
// after 1
// after 2
```

This is a useful tool. To process a folder before its contents, do the work before the recursive call. If the contents must be finished first, as when deleting a folder tree, do it after.

## Stack overflow

The call stack has a fixed maximum size, commonly 1 MB for a program's main thread on Windows and 8 MB on Linux. If calls keep adding frames without returning, the space runs out. This is a **stack overflow**.

There are two causes, with different fixes:

| Cause | Example | Fix |
| --- | --- | --- |
| The recursion never reaches a base case | `Factorial(n)` where the call passes `n` instead of `n - 1` | Correct the base case or the progress toward it |
| The recursion is correct but too deep | One call per item in a list of a million items | Use a loop or your own stack: see [Recursion or Iteration](04-Recursion-or-Iteration.md) |

In .NET, a stack overflow ends the process. A `try`/`catch` around the call won't save it, so it has to be prevented rather than handled.

### Depth is not the number of calls

What fills the stack is **recursion depth**: the number of unfinished calls at one moment. That can be far smaller than the total number of calls, because a frame is freed as soon as its call returns.

Take a folder tree with 100,000 folders, nested at most 10 levels deep. The `TotalSize` function from the [README](../README.md#the-problem-it-solves) makes 100,000 calls, but there are never more than 10 of its frames on the stack.
