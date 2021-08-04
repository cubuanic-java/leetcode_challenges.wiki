# Tips & Tricks

- [Math](#Math)
- [Python](#Python)

## Math

- Sum of consecutive integers: 1/2 * n * (n+1)

## Python

- If the number of iterations is known beforehand; use a for loop instead of while. (Example: merging two arrays, [LC 11](https://github.com/mccornet/leetcode_challenges/wiki/LC-11.-Container-with-the-most-water-(Medium))

- Avoid using max in every iteration
  ```python
  if a < b: a = b  # a lot faster than using max
  a = max(a, b)
  ```

- a * a seems faster than a ** 2

- Sorting semi sorted arrays is faster using sort due to the very clever timsort algorythm in python. Examples: [LC 997](https://github.com/mccornet/leetcode_challenges/wiki/LC-977.-Squares-of-a-Sorted-Array)

- Use tuple unpacking to reverse a list in-place
  ```python
  reverse, reverse.next, head = head, reverse, head.next
  ```

- Squaring a value is faster than abs(), in c++ this is not the case [LC 977](https://github.com/mccornet/leetcode_challenges/wiki/LC-977.-Squares-of-a-Sorted-Array)

## C++

- Include these lines for a significant speed-up [source](https://www.geeksforgeeks.org/fast-io-for-competitive-programming/)
  ```cpp
  ios::sync_with_stdio(false);
  cin.tie(NULL);
  ```