## 01. 75 DAYS GFG POTD ARTICLE CHALLENGE CHALLENGE(DAY 2/75)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-k-unique-characters-substring0853/1)

### Problem Description

**Task:** You are given a string s consisting only lowercase alphabets and an integer k. Your task is to find the length of the longest substring that contains exactly k distinct characters.Note : If no such substring exists, return -1. Examples:Input: s = "aabacbebebe", k = 3

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** The longest substring with exactly 3 distinct characters is "cbebebe", which includes 'c', 'b', and 'e'.

##### Example 2

- **Input:**
```text
s = "aaaa", k = 2
```
- **Output:**
```text
7
```
- **Explanation:** The entire string "aabaaab" has exactly 2 unique characters 'a' and 'b', making it the longest valid substring.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 16:10:41
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int longestKSubstr(String s, int k) {
        int n = s.length() ;
        int low = 0 ;
        int res = -1 ;
        
        Map<Character , Integer> freq = new HashMap<>();
        
        for(int high = 0 ; high<n ; high++){
            char c = s.charAt(high);
            freq.put(c , freq.getOrDefault(c , 0)+1) ;
        
        
            while(freq.size()>k){
                char leftchar = s.charAt(low);
                freq.put(leftchar , freq.get(leftchar)-1);
                if(freq.get(leftchar)==0){
                    freq.remove(leftchar);
                }
                low++;
            }
            
            
            if(freq.size()==k){
                int len = high-low+1 ;
                res = Math.max(res , len);
            }
        }
        
        return res;
    }
}
```

*Generated on: 11/12/2026, 16:13:43*