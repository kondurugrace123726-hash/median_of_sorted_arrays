# median_of_sorted_arrays
Two sorted arrays nums1 and nums2 of sizes m and n, return the median of the two sorted arrays.

Approach:
We use Binary Search Partitioning:
Always perform binary search on the smaller array.

Partition both arrays so that:
Left side elements ≤ Right side elements.

Once correct partition is found:
If total length is even, median = average of middle two values.
If odd, median = max of left side.

Complexity:
Time Complexity: O(log(min(m,n)))
Space Complexity: O(1)

Example
Input:
nums1 = [1,2]
nums2 = [3,4]

Output:
2.5
