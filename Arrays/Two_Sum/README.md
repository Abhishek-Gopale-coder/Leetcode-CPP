# Two Sum

**LeetCode Problem:** [1. Two Sum](https://leetcode.com/problems/two-sum/)

**Difficulty:** Easy

**Topic:** Array, Hash Table

## Problem Statement

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to the target.

- Each input has exactly one solution.
- You cannot use the same element twice.
- You can return the answer in any order.

## Example

**Input:**
```text
nums = [2, 7, 11, 15]
target = 9
```

**Output:**
```text
[0, 1]
```

**Explanation:**

`nums[0] + nums[1] = 2 + 7 = 9`

Therefore, the answer is `[0, 1]`.

## Approaches

### 1. Brute Force

- Use two nested loops to check every possible pair.
- If the sum equals the target, return their indices.

| Complexity | Value |
|---|---|
| Time | O(n²) |
| Space | O(1) |

**File:** `brute_force.cpp`

### 2. Hash Map – Two Pass

- First, store each array element and its index in an `unordered_map`.
- Then, calculate the complement for each element.
- Search for the complement in the hash map.
- Return both indices if found.

| Complexity | Value |
|---|---|
| Time | O(n) average |
| Space | O(n) |

**File:** `hash_map_two_pass.cpp`

### 3. Hash Map – One Pass (Optimized)

- Traverse the array once.
- Calculate the complement: `target - nums[i]`.
- Check whether the complement already exists in the hash map.
- If found, return both indices.
- Otherwise, store the current element and its index.

| Complexity | Value |
|---|---|
| Time | O(n) average |
| Space | O(n) |

**File:** `hash_map_one_pass.cpp`

## Key Learnings

- Practised array traversal using nested loops.
- Learned how `unordered_map` stores key-value pairs.
- Understood how to retrieve an index using a hash map.
- Learned the difference between two-pass and one-pass hashing.
- Improved time complexity from O(n²) to O(n) average.

## Files

| File | Approach |
|---|---|
| `brute_force.cpp` | Nested loops |
| `hash_map_two_pass.cpp` | Two-pass hashing |
| `hash_map_one_pass.cpp` | One-pass hashing |

---

**Status:** Solved and optimized.

**Language:** C++
