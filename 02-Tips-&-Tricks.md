# Tips & Tricks

## Math

- Sum of consecutive integers: 1/2 * n * (n+1)

## Python

- If the number of iterations is known beforehand; use a for loop instead of while.

- ```python
  if a < b: a = b  # a lot faster than using max
  a = max(a, b)
  ```

## C++

- Include these lines for a significant speed-up [source](https://www.geeksforgeeks.org/fast-io-for-competitive-programming/)
  ```cpp
  ios::sync_with_stdio(false);
  cin.tie(NULL);
  ```