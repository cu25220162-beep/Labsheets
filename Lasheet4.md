# Data Structures Lab - Lab Sheet 04
**Topic:** Linked List Operations (Singly, Doubly, and Circular Linked Lists)  
**University:** COER University | **Language:** C++

---

### Task 1: Create and Display a Singly Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

int main() {
    Node *head = nullptr, *temp = nullptr, *newNode = nullptr;
    int n, val;

    cout << "Enter number of nodes: ";
    cin >> n;

    for (int i = 0; i < n; i++) {
        cout << "Enter data for node " << i + 1 << ": ";
        cin >> val;
        newNode = new Node{val, nullptr};
        if (head == nullptr) {
            head = temp = newNode;
        } else {
            temp->next = newNode;
            temp = newNode;
        }
    }

    cout << "Singly Linked List: ";
    temp = head;
    while (temp != nullptr) {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL\n";
    return 0;
}
```
**Sample Output:**
```text
Enter number of nodes: 3
Enter data for node 1: 10
Enter data for node 2: 20
Enter data for node 3: 30
Singly Linked List: 10 -> 20 -> 30 -> NULL
```

---

### Task 2: Insert a Node at the Beginning of a Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void insertAtBeginning(Node*& head, int val) {
    Node* newNode = new Node{val, head};
    head = newNode;
}

void display(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL\n";
}

int main() {
    Node* head = nullptr;
    insertAtBeginning(head, 30);
    insertAtBeginning(head, 20);
    insertAtBeginning(head, 10);

    cout << "List after inserting at beginning: ";
    display(head);
    return 0;
}
```
**Sample Output:**
```text
List after inserting at beginning: 10 -> 20 -> 30 -> NULL
```

---

### Task 3: Insert a Node at the End of a Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void insertAtEnd(Node*& head, int val) {
    Node* newNode = new Node{val, nullptr};
    if (head == nullptr) {
        head = newNode;
        return;
    }
    Node* temp = head;
    while (temp->next != nullptr) {
        temp = temp->next;
    }
    temp->next = newNode;
}

void display(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL\n";
}

int main() {
    Node* head = nullptr;
    insertAtEnd(head, 10);
    insertAtEnd(head, 20);
    insertAtEnd(head, 30);

    cout << "List after inserting at end: ";
    display(head);
    return 0;
}
```
**Sample Output:**
```text
List after inserting at end: 10 -> 20 -> 30 -> NULL
```

---

### Task 4: Insert a Node at a Given Position

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void insertAtPosition(Node*& head, int val, int pos) {
    Node* newNode = new Node{val, nullptr};
    if (pos == 1) {
        newNode->next = head;
        head = newNode;
        return;
    }
    Node* temp = head;
    for (int i = 1; i < pos - 1 && temp != nullptr; i++) {
        temp = temp->next;
    }
    if (temp == nullptr) {
        cout << "Position out of range.\n";
        delete newNode;
        return;
    }
    newNode->next = temp->next;
    temp->next = newNode;
}

void display(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL\n";
}

int main() {
    Node* head = new Node{10, new Node{30, nullptr}};
    insertAtPosition(head, 20, 2);

    cout << "List after inserting 20 at position 2: ";
    display(head);
    return 0;
}
```
**Sample Output:**
```text
List after inserting 20 at position 2: 10 -> 20 -> 30 -> NULL
```

---

### Task 5: Delete a Node from the Beginning

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void deleteFromBeginning(Node*& head) {
    if (head == nullptr) {
        cout << "List is empty.\n";
        return;
    }
    Node* temp = head;
    head = head->next;
    delete temp;
}

void display(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL\n";
}

int main() {
    Node* head = new Node{10, new Node{20, new Node{30, nullptr}}};
    deleteFromBeginning(head);

    cout << "List after deleting from beginning: ";
    display(head);
    return 0;
}
```
**Sample Output:**
```text
List after deleting from beginning: 20 -> 30 -> NULL
```

---

### Task 6: Delete a Node from the End

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void deleteFromEnd(Node*& head) {
    if (head == nullptr) {
        cout << "List is empty.\n";
        return;
    }
    if (head->next == nullptr) {
        delete head;
        head = nullptr;
        return;
    }
    Node* temp = head;
    while (temp->next->next != nullptr) {
        temp = temp->next;
    }
    delete temp->next;
    temp->next = nullptr;
}

void display(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL\n";
}

int main() {
    Node* head = new Node{10, new Node{20, new Node{30, nullptr}}};
    deleteFromEnd(head);

    cout << "List after deleting from end: ";
    display(head);
    return 0;
}
```
**Sample Output:**
```text
List after deleting from end: 10 -> 20 -> NULL
```

---

### Task 7: Delete a Node from a Given Position

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void deleteAtPosition(Node*& head, int pos) {
    if (head == nullptr) return;
    if (pos == 1) {
        Node* temp = head;
        head = head->next;
        delete temp;
        return;
    }
    Node* temp = head;
    for (int i = 1; i < pos - 1 && temp->next != nullptr; i++) {
        temp = temp->next;
    }
    if (temp->next == nullptr) {
        cout << "Position out of range.\n";
        return;
    }
    Node* nodeToDelete = temp->next;
    temp->next = nodeToDelete->next;
    delete nodeToDelete;
}

void display(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL\n";
}

int main() {
    Node* head = new Node{10, new Node{20, new Node{30, nullptr}}};
    deleteAtPosition(head, 2);

    cout << "List after deleting node at position 2: ";
    display(head);
    return 0;
}
```
**Sample Output:**
```text
List after deleting node at position 2: 10 -> 30 -> NULL
```

---

### Task 8: Search for an Element in a Singly Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

int searchElement(Node* head, int key) {
    int pos = 1;
    while (head != nullptr) {
        if (head->data == key) return pos;
        head = head->next;
        pos++;
    }
    return -1;
}

int main() {
    Node* head = new Node{10, new Node{20, new Node{30, nullptr}}};
    int key = 20;
    int pos = searchElement(head, key);

    if (pos != -1)
        cout << "Element " << key << " found at position " << pos << endl;
    else
        cout << "Element not found.\n";
    return 0;
}
```
**Sample Output:**
```text
Element 20 found at position 2
```

---

### Task 9: Count the Total Number of Nodes in a Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

int countNodes(Node* head) {
    int count = 0;
    while (head != nullptr) {
        count++;
        head = head->next;
    }
    return count;
}

int main() {
    Node* head = new Node{10, new Node{20, new Node{30, new Node{40, nullptr}}}};
    cout << "Total number of nodes: " << countNodes(head) << endl;
    return 0;
}
```
**Sample Output:**
```text
Total number of nodes: 4
```

---

### Task 10: Find the Maximum and Minimum Element in a Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void findMinMax(Node* head) {
    if (head == nullptr) return;
    int minVal = head->data, maxVal = head->data;
    head = head->next;
    while (head != nullptr) {
        if (head->data < minVal) minVal = head->data;
        if (head->data > maxVal) maxVal = head->data;
        head = head->next;
    }
    cout << "Minimum: " << minVal << ", Maximum: " << maxVal << endl;
}

int main() {
    Node* head = new Node{25, new Node{10, new Node{45, new Node{15, nullptr}}}};
    findMinMax(head);
    return 0;
}
```
**Sample Output:**
```text
Minimum: 10, Maximum: 45
```

---

### Task 11: Reverse a Singly Linked List

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

void reverseList(Node*& head) {
    Node *prev = nullptr, *curr = head, *next = nullptr;
    while (curr != nullptr) {
