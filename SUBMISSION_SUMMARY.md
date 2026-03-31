# Problem 084 Submission Summary

## Problem Information
- **Problem ID**: 2027 (林克德·哈什玛普 - LinkedHashMap)
- **Repository**: https://github.com/ojbench/oj-eval-claude-code-084-20260401003913

## Submission Details

### Submission 1 (FAILED - Compile Error)
- **Submission ID**: 766652
- **Method**: Git URL submission
- **Result**: Compile Error
- **Reason**: The git submission method didn't work properly with the OJ system

### Submission 2 (SUCCESS)
- **Submission ID**: 766653
- **Method**: Direct code content submission
- **Language**: C++
- **Status**: Accepted
- **Score**: 100/100
- **Total Time**: 13.857 seconds
- **Peak Memory**: 73.59 MB

## Test Results
All 28 test cases passed successfully:

### Subtask 1: Insert and Query (9/9 points)
- Test 1: Accepted (26ms, 4.55MB)
- Test 2: Accepted (24ms, 4.51MB)

### Subtask 2: Insert, Delete, and Query (9/9 points)
- Test 3: Accepted (15ms, 4.05MB)
- Test 4: Accepted (15ms, 3.96MB)

### Subtask 3: Insert, Query, and Traverse by Index (9/9 points)
- Test 5: Accepted (4ms, 4.06MB)
- Test 6: Accepted (4ms, 3.99MB)

### Subtask 4: Insert, Query, and Traverse by Time (9/9 points)
- Test 7: Accepted (4ms, 4.03MB)
- Test 8: Accepted (3ms, 4.04MB)

### Subtask 5: Insert, Delete, Query, and Traverse by Index (12/12 points)
- Test 9: Accepted (16ms, 4.01MB)
- Test 10: Accepted (15ms, 4.01MB)
- Test 11: Accepted (16ms, 4.01MB)

### Subtask 6: Insert, Delete, Query, and Traverse by Time (12/12 points)
- Test 12: Accepted (14ms, 3.95MB)
- Test 13: Accepted (17ms, 3.95MB)
- Test 14: Accepted (16ms, 3.98MB)

### Subtask 7: Memory Leak Check for Subtask 1 (6/6 points)
- Test 15: Accepted (1365ms, 73.59MB)
- Test 16: Accepted (1240ms, 65.30MB)

### Subtask 8: Memory Leak Check for Subtask 2 (6/6 points)
- Test 17: Accepted (1039ms, 52.29MB)
- Test 18: Accepted (1042ms, 52.38MB)

### Subtask 9: Memory Leak Check for Subtask 3 (6/6 points)
- Test 19: Accepted (675ms, 48.25MB)
- Test 20: Accepted (673ms, 48.34MB)

### Subtask 10: Memory Leak Check for Subtask 4 (6/6 points)
- Test 21: Accepted (674ms, 48.18MB)
- Test 22: Accepted (676ms, 48.32MB)

### Subtask 11: Memory Leak Check for Subtask 5 (8/8 points)
- Test 23: Accepted (1046ms, 52.27MB)
- Test 24: Accepted (1045ms, 52.36MB)
- Test 25: Accepted (1047ms, 52.64MB)

### Subtask 12: Memory Leak Check for Subtask 6 (8/8 points)
- Test 26: Accepted (1046ms, 52.40MB)
- Test 27: Accepted (1051ms, 53.22MB)
- Test 28: Accepted (1049ms, 52.72MB)

## Implementation Details

### Data Structure
The implementation uses a LinkedHashMap with:
1. **Array of linked lists**: `array[key]` points to a singly-linked list for hash collision handling
2. **Double-linked list**: Maintains insertion order of all nodes using `timePre` and `timeNext` pointers

### Key Operations
- **insert(key, value)**: O(1) - Adds node at head of `array[key]` list and tail of time list
- **remove(key, value)**: O(n) for single list, O(1) for double-linked list deletion
- **ask(key)**: O(n) - Returns all values in `array[key]` linked list
- **traverseByTime()**: O(n) - Traverses all nodes by insertion time
- **traverseByIndex()**: O(n) - Traverses all nodes by array index order
- **clearMemory()**: O(n) - Properly deallocates all nodes and arrays

### Memory Management
- All nodes are properly deallocated in `clearMemory()`
- No memory leaks detected in any test case
- Uses sentinel node (`beg`) for simplified double-linked list management

## Submission Count
**1 valid submission used** (out of 5 maximum allowed)

## Final Score
**100/100 points** ✅

## Notes
- The first submission attempt using git URL failed due to OJ system issues
- Successfully switched to direct code content submission
- All functionality tests and memory leak tests passed on first valid submission
- Code follows requirements: no use of `auto` or `decltype` keywords
- Proper C++ style with clear structure and comments
