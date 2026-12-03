# Data Structures Lab - Lab Sheet 07
**Topic:** Binary Tree and Binary Search Tree (BST) Operations  
**University:** COER University | **Language:** C++

---

### Task 8: Create a Binary Tree Using Dynamically Allocated Nodes and Display Its Structure

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

void displayTree(Node* root, int space = 0) {
    if (root == nullptr) return;
    space += 5;
    displayTree(root->right, space);
    cout << endl;
    for (int i = 5; i < space; i++) cout << " ";
    cout << root->data << "\n";
    displayTree(root->left, space);
}

int main() {
    Node* root = new Node(10);
    root->left = new Node(20);
    root->right = new Node(30);
    root->left->left = new Node(40);
    root->left->right = new Node(50);

    cout << "Binary Tree Structure (90-degree rotated):";
    displayTree(root);
    return 0;
}
```
**Sample Output:**
```text
Binary Tree Structure (90-degree rotated):
     30

10

          50

     20

          40
```

---

### Task 9: Implement Inorder Traversal of a Binary Tree

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

void inorder(Node* root) {
    if (root == nullptr) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = new Node(1);
    root->left = new Node(2);
    root->right = new Node(3);
    root->left->left = new Node(4);
    root->left->right = new Node(5);

    cout << "Inorder Traversal: ";
    inorder(root);
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Inorder Traversal: 4 2 5 1 3 
```

---

### Task 10: Implement Preorder Traversal of a Binary Tree

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

void preorder(Node* root) {
    if (root == nullptr) return;
    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

int main() {
    Node* root = new Node(1);
    root->left = new Node(2);
    root->right = new Node(3);
    root->left->left = new Node(4);
    root->left->right = new Node(5);

    cout << "Preorder Traversal: ";
    preorder(root);
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Preorder Traversal: 1 2 4 5 3 
```

---

### Task 11: Implement Postorder Traversal of a Binary Tree

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

void postorder(Node* root) {
    if (root == nullptr) return;
    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}

int main() {
    Node* root = new Node(1);
    root->left = new Node(2);
    root->right = new Node(3);
    root->left->left = new Node(4);
    root->left->right = new Node(5);

    cout << "Postorder Traversal: ";
    postorder(root);
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Postorder Traversal: 4 5 2 3 1 
```

---

### Task 12: Implement All Three Traversals (Inorder, Preorder, Postorder) for the Same Binary Tree

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

void inorder(Node* r) {
    if (!r) return;
    inorder(r->left);
    cout << r->data << " ";
    inorder(r->right);
}

void preorder(Node* r) {
    if (!r) return;
    cout << r->data << " ";
    preorder(r->left);
    preorder(r->right);
}

void postorder(Node* r) {
    if (!r) return;
    postorder(r->left);
    postorder(r->right);
    cout << r->data << " ";
}

int main() {
    Node* root = new Node(10);
    root->left = new Node(20);
    root->right = new Node(30);
    root->left->left = new Node(40);
    root->left->right = new Node(50);

    cout << "Inorder   : "; inorder(root); cout << endl;
    cout << "Preorder  : "; preorder(root); cout << endl;
    cout << "Postorder : "; postorder(root); cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Inorder   : 40 20 50 10 30 
Preorder  : 10 20 40 50 30 
Postorder : 40 50 20 30 10 
```

---

### Task 13: Create a Binary Search Tree (BST) by Inserting n Elements

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

Node* insert(Node* root, int val) {
    if (root == nullptr) return new Node(val);
    if (val < root->data) root->left = insert(root->left, val);
    else if (val > root->data) root->right = insert(root->right, val);
    return root;
}

void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;
    int n, val;
    cout << "Enter number of elements: ";
    cin >> n;
    cout << "Enter " << n << " elements: ";
    for (int i = 0; i < n; i++) {
        cin >> val;
        root = insert(root, val);
    }
    cout << "BST Created (Inorder): ";
    inorder(root);
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Enter number of elements: 5
Enter 5 elements: 50 30 70 20 40
BST Created (Inorder): 20 30 40 50 70 
```

---

### Task 14: Perform Searching in a Binary Search Tree for a Given Key

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

Node* insert(Node* root, int val) {
    if (!root) return new Node(val);
    if (val < root->data) root->left = insert(root->left, val);
    else root->right = insert(root->right, val);
    return root;
}

bool search(Node* root, int key) {
    if (!root) return false;
    if (root->data == key) return true;
    if (key < root->data) return search(root->left, key);
    return search(root->right, key);
}

int main() {
    Node* root = nullptr;
    int keys[] = {50, 30, 70, 20, 40};
    for (int k : keys) root = insert(root, k);

    int target = 40;
    if (search(root, target))
        cout << "Key " << target << " found in BST.\n";
    else
        cout << "Key " << target << " not found in BST.\n";
    return 0;
}
```
**Sample Output:**
```text
Key 40 found in BST.
```

---

### Task 15: Perform Insertion in a BST and Display Its Inorder Traversal

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

Node* insert(Node* root, int val) {
    if (!root) return new Node(val);
    if (val < root->data) root->left = insert(root->left, val);
    else if (val > root->data) root->right = insert(root->right, val);
    return root;
}

void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;
    root = insert(root, 45);
    root = insert(root, 15);
    root = insert(root, 79);
    root = insert(root, 90);
    root = insert(root, 10);

    cout << "Inorder Traversal after insertion: ";
    inorder(root);
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Inorder Traversal after insertion: 10 15 45 79 90 
```

---

### Task 16: Delete a Leaf Node from a Binary Search Tree

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

Node* insert(Node* root, int val) {
    if (!root) return new Node(val);
    if (val < root->data) root->left = insert(root->left, val);
    else root->right = insert(root->right, val);
    return root;
}

Node* deleteLeaf(Node* root, int key) {
    if (!root) return nullptr;
    if (key < root->data) root->left = deleteLeaf(root->left, key);
    else if (key > root->data) root->right = deleteLeaf(root->right, key);
    else {
        if (!root->left && !root->right) {
            delete root;
            return nullptr;
        }
    }
    return root;
}

void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;
    for (int x : {50, 30, 70, 20}) root = insert(root, x);

    root = deleteLeaf(root, 20); // 20 is a leaf node
    cout << "Inorder after deleting leaf node 20: ";
    inorder(root);
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Inorder after deleting leaf node 20: 30 50 70 
```

---

### Task 17: Delete a Node Having One Child from a Binary Search Tree

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left, *right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

Node* insert(Node* root, int val) {
    if (!root) return new Node(val);
