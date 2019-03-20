Various methods used to find the _kth_ element of an unsorted array.

### Minimum (_0th_) or Maximum (_nth_)
Simply keep track for the minimum (or maximum) element you have seen as you traverse the array. If a new element is less than the stored minimum element (or greater than the stored maximum element), store the new element.

Since the minimum will always be less than all of the other elements, there is only one element to store and compare.

Minimum and maximum can be searched for simultaneously in O(n) time with O(1) space.

### Partial Sort

A partial sort to find the _kth_ element can be implemented using this selection subroutine. To find the _kth_ smallest element, conduct k traversals of the unsorted section of the array in to select the minimum value. This runs in O(kn) time.

This partial sort can be continued to a complete sort of all n elements; this is called selection sort and it runs in O(kn) time.

### Median

Finding the _n/2th_ (median) element of an unsorted array using the partial sort mentioned above is order O(kn) time where k is n/2. Thus, it is O(n^2).

However, algorithms exist that can achieve average case linear performance to find the median (_n/2th_) element of an unsorted array.

### Quickselect

Quickselect is an algorithm that uses partition-based selection and can achieve linear performance.

In this algorithm, all elements are compared to a single element called the pivot. After these comparisons, all elements are determined to be less than or greater than this pivot. In an effort to find the _kth_ element, it is only necessary to continue searching in the section where the _kth_ element lies. Thus, the next iteration of pivot comparisons is only necessary on one section. The algorithm continues until the pivot element is locked into its final location and it is at the _kth_ position of the array.

#### Psuedocode (Python3)
```
def findKthLargest(self, nums: List[int], k: int) -> int:
    n = len(nums)
    target = n - k
    right = n - 1
    left = 0
    while True:
        pivot = nums[right]
        toBeSwapped = left
        for idx in range(left, right + 1):
            if nums[idx] <= pivot:
                temp = nums[idx]
                nums[idx] = nums[toBeSwapped]
                nums[toBeSwapped] = temp
                savedIdx = toBeSwapped
                toBeSwapped += 1
        if savedIdx == target:
            return nums[savedIdx]
        elif savedIdx < target:
            left = savedIdx + 1
        else:
            right = savedIdx - 1
```

#### Example: 9 elements, searching for the median element _5th_
```
 5   9   3   1  6  2  8  4 [7]
 5   3   1   6  2  4 [7] 9  8 # Pivot must be element 6, the 5th element is in the section to the left.
 5   3   1   6  2 [4]
 3   1   2  [4] 5  6          # Pivot must be element 4, the 5th element is in the section to the right.
                5 [6]
                5 [6]         # Pivot must be element 6, the 5th element is in the section to the left.
               [5]            # Pivot must be element 5, the pivot is the 5th element.
```
The Quickselect algorithm has a similar time complexity analysis to the Quicksort algorithm with respect to worst case and average case. On any input, its worst case is O(n^2) and average case O(n). On randomized input, its worst case drops to O(n). In practice, it is known as an efficient algorithm for element selection.

### Sources

### Practice

[LeetCode Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/)



