# Two Sum Problem - C++ Solution

## Problem Statement
Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to the target.

**Constraints:**
- 2 <= nums.length <= 10^4
- -10^9 <= nums[i] <= 10^9
- -10^9 <= target <= 10^9
- Only one valid answer exists.

---

## Examples
**Input:** nums = [2,7,11,15], target = 9  
**Output:** [0,1]  

---

## Approach
- Used an **unordered_map** for O(n) time complexity.
- For each element:
  - Check if `target - nums[i]` exists in the map.
  - If yes, return the pair of indices.
  - If not, add `nums[i]` to the map with its index.

---

## Complexity
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

---

## How to Run
```bash
g++ main.cpp -o two_sum
./two_sum
