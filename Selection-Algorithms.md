Various methods used to find the _kth_ element of an unsorted array.

### Minimum (_0th_) or Maximum (_nth_)

In the special case that k is 0 or n, the algorithm becomes very simple.

Traverse the list and keep track for the minimum (or maximum) element you have seen. If a new element is less than the stored minimum element (or greater than the stored maximum element), store the new element.

Since the minimum will always be less than all of the other elements, there is only one element to store and compare.

Minimum and maximum can both be found in O(n) time with O(1) space.

### Sorting

If the list is sorted, finding the _kth_ element is trivial since it exists at the _kth_ index. However, sorting a list is not trivial. There are many algorithms for sorting so we can expect O(n lg n) time complexity for this task.

Do we need to sort an entire list only to find a few elements?

### Partial Sort

We can use a partial sort to find the _kth_ element. To find the _kth_ smallest element, conduct k traversals of the unsorted section of the list in order to select the minimum value. This runs in O(kn) time.

Finding the _n/2th_ (median) element of an unsorted array using this partial sort is order O(n^2) time since k is n/2.

This partial sort can be continued for a complete sort of all n elements; this is called selection sort and it runs in O(n^2) time.

### Partial Sort With Data Structures

Using a priority queue, the minimum (or maximum) value can be extracted in O(log n) time. Finding the _kth_ element can be achieved by extracting the minimum value k times. Since k can be of the order n, we can expect this algorithm to run in O(n log n) time.

#### Pseudocode (C)
```
int extractMin(int *nums, int *numsSize)
{
    if (*numsSize == 0)
        return -1;
    int ret = nums[0];
    swap(nums, 1, *numsSize);
    *numsSize -= 1;
    heapify(nums, *numsSize, 1);
    return ret;
}

int findKthLargest(int *nums, int numsSize, int k) {
    if (numsSize == 0)
        return -1;
    if (k > numsSize)
        return nums[0];
    int ret;
    build_heap(nums, numsSize);
    for (int i = 0; i < k; i++)
        ret = extractMin(nums, &numsSize);
    return ret;
}
```

Yet, using a priority queue requires building a priority queue. When using a heap as the priority queue, the data structure can be built in O(n) time.

#### Pseudocode (C)
```
void heapify(int *nums, int numsSize, int pos)
{
    int c = 2*pos;
    int idx = pos;
    for (int i = 0; i < 2; i++)
    {
        if (c + i > numsSize)
            break;
        if (compare(nums, idx, c + i))
            idx = c + i;
    }
    if (idx != pos)
    {
        swap(nums, pos, idx);
        heapify(nums, numsSize, idx);
    }
}

void build_heap(int *nums, int numsSize)
{
    int pos = (int)pow(2, floor(log2(numsSize))) - 1;
    for (; pos > 0; pos--)
        heapify(nums, numsSize, pos);
}
```

Building the heap and finding the _kth_ element in an array requires O(n log n) time. Though it is optimized, it is of the same order as sorting the array completely.

Finally, algorithms exist that can achieve average case linear performance to find the _kth_ element of an unsorted array.

### Quickselect

Quickselect is an algorithm that uses partition-based selection and can achieve linear performance.

In this algorithm, all elements are compared to a single element called the pivot. After these comparisons, all elements are determined to be less than or greater than this pivot. In an effort to find the _kth_ element, it is only necessary to continue searching in the section where the _kth_ element lies. Thus, the next iteration of pivot comparisons is only necessary on one section. The algorithm continues until the pivot element is locked into its final location and it is at the _kth_ position of the array.

#### Pseudocode (Python3)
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
In the average case, the number of comparisons for this algorithm follows roughly to the following summation: `n + n/2 + n/4 + n/8 + ... + 1`. We know that this sum is of order O(n).

The Quickselect algorithm has a similar time complexity analysis to the Quicksort algorithm with respect to worst case and average case. On any input, its worst case is O(n^2) and average case O(n). On randomized input, its worst case drops to O(n). In practice, it is known as an efficient algorithm for element selection.

### Sources

[Wikipedia Quickselect](https://en.wikipedia.org/wiki/Quickselect)

### Practice

[LeetCode Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/)
