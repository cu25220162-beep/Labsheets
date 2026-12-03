# Data Structures Lab - Lab Sheet 06
**Topic:** Queue Operations (Linear Queue, Circular Queue, Linked List Queue)  
**University:** COER University | **Language:** C++

---

### Task 1: Implement a Queue Using an Array (Enqueue, Dequeue, Peek, Display)

```cpp
#include <iostream>
using namespace std;

#define MAX 5

class Queue {
    int arr[MAX];
    int front, rear;
public:
    Queue() {
        front = -1;
        rear = -1;
    }

    void enqueue(int x) {
        if (rear == MAX - 1) {
            cout << "Queue Overflow\n";
            return;
        }
        if (front == -1) front = 0;
        arr[++rear] = x;
        cout << x << " enqueued into queue\n";
    }

    void dequeue() {
        if (front == -1 || front > rear) {
            cout << "Queue Underflow\n";
            return;
        }
        cout << arr[front++] << " dequeued from queue\n";
        if (front > rear) front = rear = -1;
    }

    void peek() {
        if (front == -1 || front > rear) {
            cout << "Queue is Empty\n";
            return;
        }
        cout << "Front element is: " << arr[front] << endl;
    }

    void display() {
        if (front == -1 || front > rear) {
            cout << "Queue is Empty\n";
            return;
        }
        cout << "Queue elements: ";
        for (int i = front; i <= rear; i++) {
            cout << arr[i] << " ";
        }
        cout << endl;
    }
};

int main() {
    Queue q;
    q.enqueue(10);
    q.enqueue(20);
    q.enqueue(30);
    q.display();
    q.peek();
    q.dequeue();
    q.display();
    return 0;
}
```
**Sample Output:**
```text
10 enqueued into queue
20 enqueued into queue
30 enqueued into queue
Queue elements: 10 20 30 
Front element is: 10
10 dequeued from queue
Queue elements: 20 30 
```

---

### Task 2: Implement Enqueue Operation (Insertion at Rear)

```cpp
#include <iostream>
using namespace std;

#define SIZE 5

int main() {
    int queue[SIZE], front = -1, rear = -1;
    int items[] = {10, 20, 30};

    for (int i = 0; i < 3; i++) {
        if (rear == SIZE - 1) {
            cout << "Queue is Full\n";
        } else {
            if (front == -1) front = 0;
            rear++;
            queue[rear] = items[i];
            cout << "Inserted " << items[i] << " at Rear index " << rear << endl;
        }
    }
    return 0;
}
```
**Sample Output:**
```text
Inserted 10 at Rear index 0
Inserted 20 at Rear index 1
Inserted 30 at Rear index 2
```

---

### Task 3: Implement Dequeue Operation (Deletion from Front)

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[5] = {10, 20, 30};
    int front = 0, rear = 2;

    if (front == -1 || front > rear) {
        cout << "Queue is Empty\n";
    } else {
        cout << "Deleted element from Front index " << front << ": " << queue[front] << endl;
        front++;
        cout << "New Front index is: " << front << " (Element: " << queue[front] << ")\n";
    }
    return 0;
}
```
**Sample Output:**
```text
Deleted element from Front index 0: 10
New Front index is: 1 (Element: 20)
```

---

### Task 4: Implement Peek Operation (Display Front Element Without Deleting)

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[5] = {15, 25, 35};
    int front = 0, rear = 2;

    if (front == -1 || front > rear) {
        cout << "Queue is Empty\n";
    } else {
        cout << "Front element (Peek): " << queue[front] << endl;
        cout << "Front index remains: " << front << " (Element not deleted)\n";
    }
    return 0;
}
```
**Sample Output:**
```text
Front element (Peek): 15
Front index remains: 0 (Element not deleted)
```

---

### Task 5: Display All Elements of a Queue from Front to Rear

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[5] = {5, 10, 15, 20};
    int front = 0, rear = 3;

    if (front == -1 || front > rear) {
        cout << "Queue is Empty\n";
    } else {
        cout << "Queue elements (Front to Rear): ";
        for (int i = front; i <= rear; i++) {
            cout << queue[i] << " ";
        }
        cout << endl;
    }
    return 0;
}
```
**Sample Output:**
```text
Queue elements (Front to Rear): 5 10 15 20 
```

---

### Task 6: Demonstrate Queue Overflow Using an Array

```cpp
#include <iostream>
using namespace std;

#define SIZE 3

int main() {
    int queue[SIZE], front = -1, rear = -1;
    int values[] = {10, 20, 30, 40};

    for (int i = 0; i < 4; i++) {
        if (rear == SIZE - 1) {
            cout << "Queue Overflow! Cannot insert " << values[i] << endl;
        } else {
            if (front == -1) front = 0;
            queue[++rear] = values[i];
            cout << "Enqueued: " << values[i] << endl;
        }
    }
    return 0;
}
```
**Sample Output:**
```text
Enqueued: 10
Enqueued: 20
Enqueued: 30
Queue Overflow! Cannot insert 40
```

---

### Task 7: Demonstrate Queue Underflow

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[3], front = -1, rear = -1;

    // Enqueue one element
    front = 0;
    queue[++rear] = 50;
    cout << "Dequeued: " << queue[front++] << endl;

    // Attempt to dequeue from empty queue
    if (front > rear || front == -1) {
        cout << "Queue Underflow! Cannot dequeue from an empty queue.\n";
    }
    return 0;
}
```
**Sample Output:**
```text
Dequeued: 50
Queue Underflow! Cannot dequeue from an empty queue.
```

---

### Task 8: Menu-Driven C++ Program Implementing All Basic Queue Operations

```cpp
#include <iostream>
using namespace std;

#define MAX 5
int queue[MAX], front = -1, rear = -1;

void enqueue() {
    int val;
    if (rear == MAX - 1) {
        cout << "Queue Overflow!\n";
        return;
    }
    cout << "Enter value to enqueue: ";
    cin >> val;
    if (front == -1) front = 0;
    queue[++rear] = val;
}

void dequeue() {
    if (front == -1 || front > rear) {
        cout << "Queue Underflow!\n";
        return;
    }
    cout << "Dequeued element: " << queue[front++] << endl;
    if (front > rear) front = rear = -1;
}

void peek() {
    if (front == -1 || front > rear) cout << "Queue is empty.\n";
    else cout << "Front element: " << queue[front] << endl;
}

void display() {
    if (front == -1 || front > rear) {
        cout << "Queue is empty.\n";
        return;
    }
    cout << "Queue: ";
    for (int i = front; i <= rear; i++) cout << queue[i] << " ";
    cout << endl;
}

int main() {
    int choice;
    do {
        cout << "\n1.Enqueue  2.Dequeue  3.Peek  4.Display  5.Exit\nChoice: ";
        cin >> choice;
        switch (choice) {
            case 1: enqueue(); break;
            case 2: dequeue(); break;
            case 3: peek(); break;
            case 4: display(); break;
            case 5: break;
            default: cout << "Invalid choice!\n";
        }
    } while (choice != 5);
    return 0;
}
```
**Sample Output:**
```text
1.Enqueue  2.Dequeue  3.Peek  4.Display  5.Exit
Choice: 1
Enter value to enqueue: 25
1.Enqueue  2.Dequeue  3.Peek  4.Display  5.Exit
Choice: 3
Front element: 25
1.Enqueue  2.Dequeue  3.Peek  4.Display  5.Exit
Choice: 5
```

---

### Task 9: Count the Number of Elements Currently Present in a Queue

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[10] = {10, 20, 30, 40, 50};
    int front = 1, rear = 4; // Elements from index 1 to 4

    int count = (front == -1 || front > rear) ? 0 : (rear - front + 1);
    cout << "Number of elements in Queue: " << count << endl;
    return 0;
}
```
**Sample Output:**
```text
Number of elements in Queue: 4
```

---

### Task 10: Search for a Given Element in a Queue

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[5] = {12, 24, 36, 48, 60};
    int front = 0, rear = 4, key = 36;
    bool found = false;

    for (int i = front; i <= rear; i++) {
        if (queue[i] == key) {
            cout << "Element " << key << " found at position " << (i - front + 1) << " from front.\n";
            found = true;
            break;
        }
    }
    if (!found) cout << "Element not found in Queue.\n";
    return 0;
}
```
**Sample Output:**
```text
Element 36 found at position 3 from front.
```

---

### Task 11: Find the Maximum and Minimum Elements in a Queue

```cpp
#include <iostream>
using namespace std;

int main() {
    int queue[5] = {34, 12, 89, 5, 42};
    int front = 0, rear = 4;

    if (front == -1 || front > rear) {
        cout << "Queue is Empty\n";
        return 0;
    }

    int minVal = queue[front], maxVal = queue[front];
    for (int i = front + 1; i <= rear; i++) {
        if (queue[i] < minVal) minVal = queue[i];
        if (queue[i] > maxVal) maxVal = queue[i];
    }

    cout << "Minimum element: " << minVal << endl;
    cout << "Maximum element: " << maxVal << endl;
    return 0;
}
```
**Sample Output:**
```text
Minimum element: 5
Maximum element: 89
```

---

### Task 12: Reverse the Elements of a Queue

```cpp
