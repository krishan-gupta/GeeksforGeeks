## 01. Triplets with Smaller Sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-triplets-with-sum-smaller-than-x5549/1)

### Problem Description

**Task:** Given an array arr[] of distinct integers and an integer sum, count the number of unique triplets of elements whose sum is strictly less than sum. A triplet is identified only by the three elements it contains, so different permutations of the same three elements are counted as one triplet.

#### Examples

##### Example 1

- **Input:**
```text
sum = 2, arr[] = [-2, 0, 1, 3]
```
- **Output:**
```text
2
```
- **Explanation:** Triplets with sum less than 2 are (-2, 0, 1) and (-2, 0, 3).

##### Example 2

- **Input:**
```text
sum = 12, arr[] = [5, 1, 3, 4, 7]
```
- **Output:**
```text
4
```
- **Explanation:** Triplets with sum less than 12 are (1, 3, 4), (5, 1, 3), (1, 3, 7) and (5, 1, 4).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 18:45:50
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    int countTriplets(int sum, int arr[]) {
        Arrays.sort(arr);
        
        int count= 0  ;
        int n = arr.length ;
        
        
        for(int i= 0 ; i < n-2 ; i++){
            int left = i+1;
            int right = n-1 ;
            
            
            while(left<right){
                int s = arr[i] + arr[left] + arr[right];
                if(s == sum){
                    right--;
                }else if (s > sum){
                    right--;
                }else if (s < sum){
                    count = count + (right - left) ;
                    left++;
                }
              
            }
            
        }
        
        return count ;
    }
}
```

*Generated on: 06/12/2026, 18:46:31*