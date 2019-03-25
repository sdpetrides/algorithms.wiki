This page discusses the properties of sorted lists and how they can be used to solve various problems.

## Differences Between Elements

### Maximum Distance Between Elements

Finding the maximum distance between elements is very straight-forward since it will always be between the smallest element and the largest element. With a single traversal, we can find the minimum and maximum values and calculate the maximum distance between elements.

This algorithm runs in O(n) time for unsorted lists and O(1) time for sorted lists.

### Minimum Distance Between Elements

In a list of _n_ elements, there are `(n-1)(n)/2` unique pairs of non-duplicate elements. If we are looking to find a minimum difference within a pair, we could look somewhere in that set of unique pairs. Checking every pair to find the minimum difference would result in an algorithm that runs in O(n^2) time. This algorithm works but can be optimized using sorting to reduce the number of possible pairs to check.

#### How it works

Sort the list of elements and iterate through the sorted list checking for the minimum difference between adjacent elements. With a sort and a single traversal, this algorithm runs in O(n log n) time.

#### Psuedocode (Python)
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

As noted above, every element in the list has a distance from every other element in the list. By sorting the list, we are placing each element adjacent to the two elements that are closest to that element. In other words, an element's two neighbors are guaranteed to be the two shortest pair differences for that element. Therefore, we are essentially applying a powerful heuristic to our search and this significantly reduces the number of pairs we need to check. With a simple traversal, checking each element and its neighbor to the right, we check each of these minimum difference candidates to find the true minimum difference pair.

### _Kth_ Smallest Difference Between Elements

If we are interested in finding the _kth_ smallest difference between elements, things get a bit tricky. Our candidate-finder heuristic seen above does not apply as neatly to this problem since _k_ may be greater than the length of input and the _kth_ smallest difference may not even exist within the list of candidates.

#### Example
```
List:  1   4   6   10   18   26
Distance from all other elements:
    1:    [3]  5   9    17   25
    4:        [2]  6    14   22
    6:            [4]   12   20
   10:                 [8]   16
   18:                      [8]
Sorted Pair Distances:
2 3 4 [5] 6 8 8 9 10 12 14 17 20 22 25
k = 4 (pair_dist[k-1])
```
Using the grid to view all of the differences between elements (with the minimum candidates in square brackets), we can see that the _fourth_ minimum distance, 5 in this case, is not included in the minimum candidates. We'll have to get creative here to avoid calculating and checking all pair distances.

Let's take a look at the grid of pair distances above. Since we calculated the grid from a sorted list, two important properties hold of any element _i_: elements to the left are less than _i_ and elements below are less an _i_. For these reasons, it is possible to count the number of elements less than or greater than a particular element in O(n) time. This will become quite useful in solving the greater question.

See below for an example traversal of this pair distance grid. Follow line of comparisons beginning with the left-most element _3_ and ending with the bottom-most element _8_.

#### Example
```
How many elements are equal to or less than 12?
[3]==[5]==[9]==17  25     # count = 3, let's try below
               ||
     [2]  [6]  14  22     # does not add any but add the elements to the left, try below
               ||
          [4] [12]==20    # can increment but then get stopped, add the elements to the left, try below
                    ||
              [8]   16    # does not add any but add the elements to the left, try below
                    ||
                   [8]    # can increment but reach the end of grid
final_count = 9 elements
```

Let's rewind to see how this routine helps us solve our problem. In the context of pair distances, the element at grid[i][j] represents the distance between list[i] and list[j]. In this problem, we are interested in finding the _kth_ smallest pair distance. Again, calculating the full sorted list of pair distances is too expensive. However, we have found an inexpensive way to find the position in said sorted pair distances list of a given pair distance. Finally, since we know the range of possible pair distances ([0, max - min]), we can use a form of binary search to quickly narrow down possible pair distances that can be the _kth_ smallest pair distance.

### How It Works

The binary search moves through the full sorted list of pair distances. We use the result from grid traversal to compare against _k_ to see if we must try a lower or higher guess for the next iteration of the binary search. When the search is complete (lo >= hi), we have found the _kth_ smallest pair distance.

#### Psuedocode (Python)
```
findKthSmallestPairDifference(list l):
    sort(l)
    lo_distance = 0
    hi_distance = l[-1] - l[0]
    while lo_distance < hi_distance:
        guess = (lo_distance + hi_distance) / 2
        count = 0
        i = 0
        for i in range(0, len(l)):
            while (j < n and l[j] - l[i] <= guess):
                j++
            count += j - i - 1
        if count < k:
            lo_distance = guess + 1
        else:
            hi_distance = guess
    return lo_distance
```

#### Example
```
List:  1   4   6   10   18   26
# KEY:
#   [counted element]
#   ?? element value is never checked

Iteration 1:
  lo_dist = 0    | [3]==[5]==[9]==17  ??
  hi_dist = 25   |               ||
  guess = 12     |     [?]  [?]  14  ??
  count = 9      |               ||
                 |          [?] [12]==20
                 |                    ||
                 |              [?]   16
                 |                    ||
                 |                   [8]

Iteration 2:
  lo_dist = 0    | [3]==[5]==9    ??  ??
  hi_dist = 12   |           ||
  guess = 6      |      [?]  [6]==14  ??
  count = 5      |                ||
                 |           [?]  12  ??
                 |                ||
                 |                8   ??
                 |                  \\  
                 |                    8

Iteration 3:
  lo_dist = 0
  hi_dist = 6
  guess = 3
  count = 2

Iteration 5:
  lo_dist = 4
  hi_dist = 6
  guess = 5
  count = 4

Iteration 5:
  lo_dist = 4
  hi_dist = 5
  guess = 4
  count = 3

Iteration 6:
  lo_dist = 4
  hi_dist = 4

return 4
```

#### How Did We Do

Let's take a look at our algorithm in parts and assess the efficiency of each. First, sorting the given input takes O(n log n). Next, the binary search lasts for approximately `log d` iterations where d is the maximum distance between two elements. Within each iteration, the sorted list undergoes the special traversal, which takes O(n) time. In total, this algorithm runs in O(n log n + d log n) time.
