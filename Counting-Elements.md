Various methods for counting elements in unsorted lists.

### Counting Elements in an Unsorted List

If we are interested in counting the number of occurrences of elements in an unsorted list, the most time efficient manner is to add the elements to a hash table and later traverse the hash table to extract the counts.

#### Example
```
3 3 4 2 3 2 3 1 3
[1] -> 1 = 1
[2] -> 1 + 1 = 2
[3] -> 1 + 1 + 1 + 1 + 1 = 5
[4] -> 1 = 1
```
This requires O(n) space and proceeds in linear time.

### Finding a Majority (Boyer-Moore Majority Vote)

If we are only interested in the counts of a certain number of elements, the algorithm changes a bit. It begins with the problem of finding a majority element.

The important property of having a majority element, is that most elements in a list are the majority. In other words, there are more elements that are the majority element than elements that are not the majority element. (Duh) This means we can hold a single counter and traverse the list incrementing when we find the majority element and decrementing when we do not find the majority element.

So how do we find the majority element in the first place?

The solution is to pick the first element and assume it is the majority. As we traverse and find that other elements are out numbering that majority candidate, we can choose a new candidate. This traversal serves to eliminate all elements that are not the majority element.

#### Psuedocode (Python3)
```
def majorityElement(self, nums: List[int]) -> int:
    candidate = 0
    count = 0
    for num in nums:
        if count == 0:
            candidate = num
        if candidate == num:
            count += 1
        else:
            count -= 1
    return candidate
```

#### Why It Works

When the count is zero, there is no majority element in the section of the list that was previously traversed. If there is a majority element, it must exist in the section of the list that has not been traversed and it will hold a majority in that section of the list. Therefore, we choose the current element as the candidate and proceed.

After we complete the first traversal, we have a final candidate element that may or may not be the majority element. We use the second traversal to check if the final candidate element holds a majority in the list.

#### Example 1
In this example, our final candidate is the majority element.
```
Find Candidate
List :  3  3  4  2  2  3  3  3  1
Cand :  3  3  3  3  2  2  3  3 [3]
Count:  1  2  1  0  1  0  1  2  1

Verify [Final Candidate = 3]
 3  3  4  2  3  2  3  3  1
+1 +1 +0 +0 +1 +0 +1 +1 +0 = 5/9 -> majority :)
```

#### Example 2
In this example, our final candidate is not the majority element.
```
Find Candidate
List :  3  6  4  2  2  3  5  4  1
Cand :  3  3  4  4  2  2  5  5 [1]
Count:  1  0  1  0  1  0  1  0  1

Verify [Final Candidate = 1]
 3  6  4  2  2  3  5  4  1
+0 +0 +0 +0 +0 +0 +0 +0 +1 = 1/9 -> not majority :(
```
#### Why This Algorithm Matters

This algorithm runs in linear time, which is the same as the hash table algorithm above. However, the Boyer-Moore algorithm can run with constant space.

### Finding Minorities

The Boyer-Moore algorithm can be modified to find other counts of elements. However, as the number of these counts increase, so does the time and space efficiency of the algorithm.

For example, imagine finding elements that represent at least a third of the list. Instead of keeping track of one candidate, we keep track of two candidates. This means possibly checking new elements against two minority candidates. Still, this algorithm runs in linear time and constant space.

#### Psuedocode (Python3)
```
def majorityElement(self, nums: List[int]) -> List[int]:
    candidateOne = candidateTwo = 0
    countOne = countTwo = 0
    for num in nums:
        if countOne == 0 and num != candidateTwo:
            candidateOne = num
        elif countTwo == 0 and num != candidateOne:
            candidateTwo = num
        if candidateOne == num:
            countOne += 1
        elif candidateTwo == num:
            countTwo += 1
        else:
            countOne -= 1
            countTwo -= 1
    countOne = 0
    countTwo = 0
    for num in nums:
        if candidateOne == num:
            countOne += 1
        elif candidateTwo == num:
            countTwo += 1
    length = len(nums)
    ret = []
    if countOne > length // 3:
        ret.append(candidateOne)
    if countTwo > length // 3:
        ret.append(candidateTwo)
    return ret
```
#### Scaling This Algorithm

If this algorithm is used to find the elements that represent smaller amounts of the list, time and space complexity increases. For example, to find elements with count greater than 3, the number of candidates and counts grows to the order of the input and the time complexity grows beyond the order of the input because of the number of comparisons at each element in the list.

For this reason, the Majority/Minority algorithm is not useful for counting many elements in an unsorted list. Return to the beginning of this article to see an algorithm and data structure (hash table) that can solve this counting problem in linear time and space.

### Sources

[Majority Voting Algorithm by Gregable.com](https://gregable.com/2013/10/majority-vote-algorithm-find-majority.html)

### Practice

[LeetCode Majority Element](https://leetcode.com/problems/majority-element/)

[LeetCode Majority Element II](https://leetcode.com/problems/majority-element-ii/)