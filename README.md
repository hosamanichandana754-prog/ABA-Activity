# DSA Activity-Based Assignment – 14 C Programs

These are example implementations for the seven topics in the assignment.

## Compile and run (Windows PowerShell / VS Code terminal)

Open the terminal in the folder containing a `.c` file, then run:

```powershell
gcc 01_Book_Stack.c -o Book_Stack
.\Book_Stack.exe
```

Replace the source and executable names for each program. You can also compile any file with:

```powershell
gcc filename.c -o program
.\program.exe
```

## Programs

1. Stack – Book management (array implementation)
2. Queue – Bank customer queue (linear array implementation)
3. Binary tree – College organization hierarchy
4. Binary tree – Preorder, inorder and postorder traversals
5. Threaded binary tree – Inorder traversal using threads
6. Threaded BST – Search and inorder traversal
7. BST – Student record search
8. BST – Product inventory insertion and deletion
9. Graph – BFS route with minimum number of edges in an unweighted graph
10. Graph – DFS social network exploration
11. Hashing – Book IDs using linear probing
12. Hashing – Employee IDs using separate chaining
13. Leftist heap – Task scheduling
14. Leftist heap – Merge two hospital emergency queues and serve highest priority

## Notes

- These programs are starting implementations. Read, compile, test and understand each one before submitting.
- Program 2 is a linear queue; it does not reuse array positions until the queue becomes empty.
- Program 9 finds a route with the fewest edges, not necessarily the shortest distance in kilometres.
- Programs 5 and 6 use an inorder-threaded binary search tree.
- In the leftist heaps, a smaller priority number means a more urgent task.
- For the report, add your own problem statement, algorithm, test cases, sample output and complexity analysis for each program.
- The student assignment asks for individual work. Make sure you understand and can explain every program, and follow your instructor's requirements.
