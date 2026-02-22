 Overview
This project demonstrates how to:

- Create a **Binary Tree** dynamically using recursion.
- Perform tree traversals:
  - ✅ Inorder Traversal
  - ✅ Preorder Traversal
  - ✅ Postorder Traversal

The user enters node values during runtime.  
Entering `-1` means **no node (NULL)**.

---

 Source Code

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *left;
    struct node *right;
};

struct node* create() {
    int x;
    struct node *newnode;

    printf("Enter data (-1 for no node): ");
    scanf("%d", &x);

    if (x == -1)
        return NULL;

    newnode = (struct node*)malloc(sizeof(struct node));
    newnode->data = x;

    printf("Enter left child of %d\n", x);
    newnode->left = create();

    printf("Enter right child of %d\n", x);
    newnode->right = create();

    return newnode;
}

void inorder(struct node *root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

void preorder(struct node *root) {
    if (root != NULL) {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct node *root) {
    if (root != NULL) {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}

int main() {
    struct node *root;

    printf("Create Binary Tree\n");
    root = create();

    printf("\nInorder Traversal: ");
    inorder(root);

    printf("\nPreorder Traversal: ");
    preorder(root);

    printf("\nPostorder Traversal: ");
    postorder(root);

    return 0;
}
```

---

## 🌲 What is a Binary Tree?

A **Binary Tree** is a hierarchical data structure in which:
- Each node has at most two children:
  - Left child
  - Right child

---

 Traversal Methods Explained

 Inorder (Left → Root → Right)
- Visits left subtree
- Visits root node
- Visits right subtree

 Preorder (Root → Left → Right)
- Visits root first
- Then left subtree
- Then right subtree

 Postorder (Left → Right → Root)
- Visits left subtree
- Visits right subtree
- Visits root last

---

 Sample Input

```
Create Binary Tree
Enter data (-1 for no node): 1
Enter left child of 1
Enter data (-1 for no node): 2
Enter left child of 2
Enter data (-1 for no node): -1
Enter right child of 2
Enter data (-1 for no node): -1
Enter right child of 1
Enter data (-1 for no node): 3
Enter left child of 3
Enter data (-1 for no node): -1
Enter right child of 3
Enter data (-1 for no node): -1
```

---

 Sample Output

```
Inorder Traversal: 2 1 3
Preorder Traversal: 1 2 3
Postorder Traversal: 2 3 1
```

---

 Time Complexity

- Tree Creation: **O(n)**
- Inorder Traversal: **O(n)**
- Preorder Traversal: **O(n)**
- Postorder Traversal: **O(n)**

Where `n` is the number of nodes.

---

 How to Compile and Run

 Compile:
```
gcc binary_tree.c -o tree
```

 Run:
```
./tree
```

---

 Concepts Used
- Binary Tree
- Recursion
- Dynamic Memory Allocation (`malloc`)
- Tree Traversal Algorithms
- Pointers and Structures C
