# Longest Valid Parentheses

## Problem Statement

Given a string containing only opening `(` and closing `)`
parentheses, find the length of the longest valid
(well-formed) parentheses substring.

## Constraints

- 0 <= s.length <= 3 * 10^4
- s[i] is either '(' or ')'.

## Approach

The solution uses a stack to store character indices
and identify valid parentheses substrings efficiently.

- Initialize the stack with `-1` as the base index.
- Push the index of every opening parenthesis.
- Pop the stack for every closing parenthesis.
- If the stack becomes empty, push the current index.
- Otherwise, calculate and update the maximum valid
  substring length.
- Return the maximum length.

## Examples

| Input | Output |
|-------|--------|
| `"(()"` | 2 |
| `")()())"` | 4 |
| `""` | 0 |
| `"()()"` | 4 |
| `"((()))"` | 6 |

## Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Technologies Used

- Java
- Stack
- Data Structures and Algorithms

## Repository Structure

```text
longest-valid-parentheses/
├── LongestValidParentheses.java
└── README.md
```

## How to Run

### 1. Compile the program

```bash
javac LongestValidParentheses.java
```

### 2. Execute the program

```bash
java LongestValidParentheses
```

### 3. Enter the input

```text
)()())
```

### 4. Expected output

```text
4
```

Enter the parentheses string without quotation marks.

## Author

**Shreya Gupta**