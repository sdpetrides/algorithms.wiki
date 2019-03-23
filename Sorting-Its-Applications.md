This page gives examples of the properties of sorted lists and how they can be used to solve various problems.

### Differences Between Elements

In a list of _n_ elements, there are `(n-1)(n)/2` unique pairs of elements. If we are looking to find a minimum difference within a pair, it will lie somewhere in that set of unique pairs. Check every pair to find the minimum difference would result in an algorithm that runs in O(n^2) time. By sorting the given list, we can significantly reduce the number of possible pairs it can be.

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

As noted above, every element in the list has a distance from every other element in the list. By sorting the list, we are placing each element adjacent to the two elements that are closest to the given element. In other words, each element and its two neighbors are guaranteed to be the two shorted pair differences for that element. Therefore, we are essentially applying a powerful heuristic to our search and this significantly reduces the number of pairs we need to check.

### Practice

[Find K-th Smallest Pair Distance](https://leetcode.com/problems/find-k-th-smallest-pair-distance/)
