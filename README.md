Longest Valid Parentheses

Problem Statement

Given a string containing only opening and closing parentheses, find the length of the longest valid parentheses substring.

Approach

The solution uses a stack to store character indices and identify valid parentheses substrings efficiently.

* Initialize the stack with -1 as the base index.
* Push the index of every opening parenthesis.
* Pop the stack for every closing parenthesis.
* Calculate and update the maximum valid substring length.

Examples

Input	Output
(()	2
)()())	4
Empty string	0

Complexity Analysis

* Time Complexity: O(n)
* Space Complexity: O(n)

Technology Used

Java, Stack, Data Structures and Algorithms.

How to Run

Compile:
javac LongestValidParentheses.java

Execute:
java LongestValidParentheses

Enter the parentheses string without quotation marks.

Author

Shreya Gupta