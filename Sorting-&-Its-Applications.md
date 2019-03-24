This page discusses the properties of sorted lists and how they can be used to solve various problems.

## Differences Between Elements

### Maximum Distance Between Elements

Finding the maximum distance between elements is very straight-forward since it will come between the smallest element and the largest element. With a single traversal, we can find the minimum and maximum values and calculate the maximum distance between elements.

This algorithm runs in O(n) time for unsorted lists and O(1) time for sorted lists.

### Minimum Distance Between Elements

In a list of _n_ elements, there are `(n-1)(n)/2` unique pairs of non-duplicate elements. If we are looking to find a minimum difference within a pair, we could look somewhere in that set of unique pairs. Checking every pair to find the minimum difference would result in an algorithm that runs in O(n^2) time. This algorithm works but can be optimized using sorting to reduce the number of possible pairs to check.

#### How it works

Sort the list of elements and iterate through the sorted list checking for the minimum difference between adjacent elements. With a sort and a single traversal, this algorithm runs in O(n log n) time.

#### Psuedocode
```
findSmallestPairDifference(list l):
    sort(l)
    saved_min = inf()
    for i is 0 to len(l)-2:
        if (l[i+1] - l[i]) < saved_min:
            saved_min  = l[i+1] - l[i]
    return saved_min
```

#### Why it works

As noted above, every element in the list has a distance from every other element in the list. By sorting the list, we are placing each element adjacent to the two elements that are closest to the given element. In other words, each element and its two neighbors are guaranteed to be the two shorted pair differences for that element. Therefore, we are essentially applying a powerful heuristic to our search and this significantly reduces the number of pairs we need to check. With a simple traversal, checking each element and its neighbor to the right, we check each of these minimum difference candidates to find the true minimum difference pair.

### _Kth_ Smallest Difference Between Elements

If we are interested in finding the _kth_ smallest difference between elements, things get more tricky. Our candidate-finder heuristic seen above does not apply as neatly to this problem since there _k_ may be greater than the length of input and the _kth_ smallest difference may not even exist within the list of candidates.

```
List:  1   5   6   8   14   17
Distance from all other elements:
     1:   [4]  5   7   13   16
     5:       [1]  3   9    12
     6:           [2]  8    11
     8:               [6]   9
    14:                    [3]
Sorted Pair Distances (no duplicates):
1 2 3 4 [5] 6 7 8 9 11 12 13 16
k = 5 (pair_dist[k-1])
```
Using the grid to view all of the differences between elements (with the minimum candidates in square brackets), we can see that the _fifth_ minimum distance is not included in the minimum candidates.




