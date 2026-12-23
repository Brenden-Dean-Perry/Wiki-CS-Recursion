[← Recursion Guide](../README.md) | [← Previous: How Recursion Runs](01-How-Recursion-Runs.md) | [Next: Branching and Memoization →](03-Branching-and-Memoization.md)

# Writing Recursive Functions

Tracing every call is a good way to learn how recursion runs, but a poor way to design it. This page shows how to work on one level at a time.

## Trust the smaller call

When writing the recursive case, **assume the function already works for smaller inputs**. Then ask only: given that answer, how do I get the answer for this input?

This is often called the **recursive leap of faith**, but it rests on solid logic. It is the same reasoning as **mathematical induction**, a proof technique with two steps:

1. Show that the base case is correct.
2. Show that *if* the smaller call is correct, this call is correct too.

If both hold, and every call moves toward a base case, the function is correct for every input. The base case makes size 0 correct, which makes size 1 correct, which makes size 2 correct, and so on. It works like dominoes: the first one falls, and each one knocks over the next.

## A method

1. **Say what the function returns, in one sentence.** You will rely on this sentence when you trust the smaller call.
2. **Find the base cases.** Which inputs have an obvious answer?
3. **Make the problem smaller.** What is left after dealing with one piece?
4. **Combine.** Turn the smaller answer into the full one.

### Worked example: palindromes

A palindrome reads the same in both directions, like `level`.

1. **Returns:** whether the characters from `left` to `right` form a palindrome.
2. **Base case:** zero or one characters always do.
3. **Smaller problem:** the same text without its first and last characters.
4. **Combine:** it is a palindrome if the outer two characters match *and* the inside is a palindrome.

```csharp
static bool IsPalindrome(string text) => Check(text, 0, text.Length - 1);

static bool Check(string text, int left, int right)
{
    if (left >= right) return true;                // Base case
    return text[left] == text[right]               // Outer characters match...
        && Check(text, left + 1, right - 1);       // ...and so does the inside
}

Console.WriteLine(IsPalindrome("level")); // True
Console.WriteLine(IsPalindrome("lever")); // False
```

If the outer characters differ, `&&` gives `false` without evaluating its right side. No further recursive calls are made, so a mismatch ends the recursion early.

`Check` is a **helper function**. It takes extra parameters that the recursion needs, so that callers of `IsPalindrome` don't have to know about them. Here they are `left` and `right`, which mark the part of the text still to be checked. The alternative is to pass a shorter string to each call, but that would copy the remaining text at every level.

## Ways to make a problem smaller

The way the input shrinks determines the recursion depth, and so the risk of a [stack overflow](01-How-Recursion-Runs.md#stack-overflow).

| Shrink by | Example | Depth |
| --- | --- | --- |
| A fixed amount | Factorial: `n` to `n - 1` | Grows in line with `n` |
| Half | Binary search: keep one half of a sorted list | Grows very slowly: about 20 for a million items |
| Following the data | Folders: move to each subfolder | The number of nested levels |

## Common mistakes

### Stepping over the base case

```csharp
// Wrong: 5, 3, 1, -1, -3, ... never equals 0.
// Any odd number crashes the program with a stack overflow.
static bool IsEvenWrong(int n) => n == 0 || IsEvenWrong(n - 2);
```

There is a base case, and `n` does shrink, but odd numbers jump past it. When the step is larger than 1, check that every possible path lands on a base case. Here, 1 needs one as well:

```csharp
// Right, for n >= 0
static bool IsEven(int n)
{
    if (n == 0) return true;
    if (n == 1) return false;
    return IsEven(n - 2);
}

Console.WriteLine(IsEven(5)); // False
```

### Ignoring the result of the recursive call

This function should report whether a folder with a given name exists anywhere in a tree. (`Folder` has a name here instead of a size, since that is what the search needs.)

```csharp
static bool ContainsWrong(Folder folder, string name)
{
    if (folder.Name == name) return true;
    foreach (var sub in folder.Subfolders)
        ContainsWrong(sub, name);      // Wrong: the answer is thrown away
    return false;
}

record Folder(string Name, Folder[] Subfolders);
```

A `return` goes back only to the **immediate caller**, not to the start of the recursion. If a deep call returns `true`, each level above must pass it on:

```csharp
static bool Contains(Folder folder, string name)
{
    if (folder.Name == name) return true;
    foreach (var sub in folder.Subfolders)
        if (Contains(sub, name)) return true;  // Found below: pass it up
    return false;                              // Not here or anywhere below
}

var root = new Folder("root", [new Folder("docs", [new Folder("drafts", [])])]);
Console.WriteLine(ContainsWrong(root, "drafts")); // False
Console.WriteLine(Contains(root, "drafts"));      // True
```

`Contains` has no separate `if` for its base case. A folder with no subfolders skips the loop, makes no recursive calls, and returns `false`. That is a base case, just an implicit one.
