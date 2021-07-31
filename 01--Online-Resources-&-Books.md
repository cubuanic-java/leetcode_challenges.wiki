# Resources and Hints

## Online Resources

### Python

- [Python Wiki on One-Liners](https://wiki.python.org/moin/Powerful%20Python%20One-Liners)
- [Geeks for Geeks python articles](https://www.geeksforgeeks.org/python-programming-language/?ref=shm)

### JavaScript

- [Eloquent JavaScript](https://eloquentjavascript.net/)

### Algorithms

- [14 Patterns](https://hackernoon.com/14-patterns-to-ace-any-coding-interview-question-c5bb3357f6ed)
- [Geeks for Geeks - Top Algo's and Data Structures](https://www.geeksforgeeks.org/top-algorithms-and-data-structures-for-competitive-programming/?ref=rp)
- [MIT 6.006 Intro Algorithms](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/index.htm)
- [Algorithm Visualization](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html)

## Books

### Algorithm and Data Structures

- [Common-Sense Guide to Data Structures and Algorithms](https://www.amazon.com/Common-Sense-Guide-Structures-Algorithms-Second-dp-1680507222/dp/1680507222/ref=dp_ob_title_bk)
- [Problem Solving with Algorithms and Data Structures using Python](https://runestone.academy/runestone/books/published/pythonds/index.html)
- [Programming Interview Problems: Dynamic Programming](https://www.amazon.com/Programming-Interview-Problems-Dynamic-solutions/dp/B08MSQ3S7V)

### Python

- [Fluent Python](https://www.amazon.com/Fluent-Python-Concise-Effective-Programming/dp/1492056359/ref=pd_lpo_1?pd_rd_i=1492056359&psc=1)
- [Python One-Liners](https://www.amazon.com/gp/product/B07ZY7XMX8)
- [Python Tricks: The Book](https://www.amazon.com/Python-Tricks-Buffet-Awesome-Features/dp/1775093301)

## Problem lists:

- https://seanprashad.com/leetcode-patterns/
- [Must do DP (LC)](https://leetcode.com/discuss/general-discussion/1050391/must-do-dynamic-programming-problems-category-wise)
- [Other LC List post](https://leetcode.com/discuss/career/449135/How-to-effectively-use-LeetCode-to-prepare-for-interviews)
- [1k problems post](https://leetcode.com/discuss/interview-question/1275185/solved-1k-problems)
- [Problems listed by quality (sheet)](https://docs.google.com/spreadsheets/d/1KfZq_onP06UDqizkLOjraOfw2qIODDqMyd-3knUu3hA/edit#gid=196839908)



## Problem Approach

> Taken from the tips page on:
>
> https://seanprashad.com/leetcode-patterns/


If input array is sorted then
- Binary search
- Two pointers

If asked for all permutations/subsets then
- Backtracking

If given a tree then
- DFS
- BFS

If given a graph then
- DFS
- BFS

If given a linked list then
- Two pointers

If recursion is banned then
- Stack

If must solve in-place then
- Swap corresponding values
- Store one or more different values in the same pointer

If asked for maximum/minumum subarray/subset/options then
- Dynamic programming

If asked for top/least K items then
- Heap

If asked for common strings then
- Map
- Trie

Else
- Map/Set for O(1) time & O(n) space
- Sort input for O(nlogn) time and O(1) space