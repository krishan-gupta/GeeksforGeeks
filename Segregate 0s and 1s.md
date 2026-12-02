## 01. Segregate 0s and 1s

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/segregate-0s-and-1s5106/1)

### Problem Description

**Task:** Given an array arr[] consisting of only 0's and 1's. Modify the array in-place to segregate 0s onto the left side and 1s onto the right side of the array. Examples :Input: arr[] = [0, 1, 0, 1, 0, 0, 1, 1, 1, 0]

#### Examples

##### Example 1

- **Output:**
```text
[1, 1]
```
- **Explanation:** There are no 0s in the given array, so the modified array is [1, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 19:53:17
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    void segregate0and1(int[] arr) {
        int i=0 ;
        int j= arr.length - 1 ;
        while(i<j){
            if(arr[i]==0){
                i++;
                continue;
            }else if(arr[j]==1){
                j--;
                continue;
            }else if(arr[i]==1 && arr[j]==0){
                arr[i]= 0;
                arr[j] = 1;
            }
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-02 19:51:29
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    void segregate0and1(int[] arr) {
        int i=0 ;
        int j= arr.length - 1 ;
        while(i<j){
            if(arr[i]==0){
                i++;
                continue;
            }else if(arr[j]==1){
                j--;
                continue;
            }else if(arr[i]==1 && arr[j]==0){
                arr[i]= 0;
                arr[j] = 1;
            }else if(arr[j]==0 && arr[j]==1){
                arr[i]= 1;
                arr[j] = 0;
            }
        }
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-12-02 17:21:18
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    void segregate0and1(int[] arr) {
        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            while (left < right && arr[left] == 0) {
                left++;
            }

            while (left < right && arr[right] == 1) {
                right--;
            }

            if (left < right) {
                arr[left] = 0;
                arr[right] = 1;
                left++;
                right--;
            }
        }
    }
}
```

*Generated on: 02/12/2026, 19:55:40*