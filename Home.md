~ Welcome to the cpp-algorithms wiki! ''' it was already here ;-)'''

# Binary Search Algorithm
  One of the widely used algorithm that can solve many well defined problems in competitive programming so far.
  It works as follows, consider you have to find number 4 in given integer array [1, 10, 5, 6, 15, 23, 9, 3, 4] (0 indexed)
  by naive Linear search method you need to compare your target element [i.e 4] with each and every integer in the given array
  that will require **9 comparisons as we have total 9 numbers** `O(N)`. Imagine for larger set it will take significant amount of time.
  
  Hence we some better approach, where binary search comes in picture..
  1. Sort them in ascending order [1, 3, 4, 5, 6, 9, 10, 15, 23]
  2. Select middle element that is 6 from sorted arrangement having index = 4
  3. Check if middle element is equal to target element or not
     * if yes then 
         > return the index of middle element
     * else 
         > check if middle element is greater than target
           _check the left part of middle element_
     * else 
         > check in right part of the middle element
  4. Repeat the 3rd step until we get the target element index or all the element exhausted.

## Code Snippet in Python:
```python
  def binary_search(array) -> int:
    def condition(value) -> bool:
        pass

    left, right = min(search_space), max(search_space) # could be [0, n], [1, n] etc. Depends on problem
    while left < right:
        mid = left + (right - left) // 2
        if condition(mid):
            right = mid
        else:
            left = mid + 1
    return left

```

 

