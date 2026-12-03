# Data Structures Lab - Lab Sheet 05
**Topic:** Stack Operations and Applications (Array Implementation, Expressions, Recursion)  
**University:** COER University | **Language:** C++

---

### Task 1: Implement a Stack Using an Array with Push, Pop, Peek, and Display

```cpp
#include <iostream>
using namespace std;

#define MAX 5

class Stack {
    int arr[MAX];
    int top;
public:
    Stack() { top = -1; }

    void push(int x) {
        if (top >= MAX - 1) {
            cout << "Stack Overflow\n";
            return;
        }
        arr[++top] = x;
        cout << x << " pushed into stack\n";
    }

    void pop() {
        if (top < 0) {
            cout << "Stack Underflow\n";
            return;
        }
        cout << arr[top--] << " popped from stack\n";
    }

    void peek() {
        if (top < 0) {
            cout << "Stack is Empty\n";
            return;
        }
        cout << "Top element is: " << arr[top] << endl;
    }

    void display() {
        if (top < 0) {
            cout << "Stack is Empty\n";
            return;
        }
        cout << "Stack elements: ";
        for (int i = top; i >= 0; i--) {
            cout << arr[i] << " ";
        }
        cout << endl;
    }
};

int main() {
    Stack s;
    s.push(10);
    s.push(20);
    s.push(30);
    s.display();
    s.peek();
    s.pop();
    s.display();
    return 0;
}
```
**Sample Output:**
```text
10 pushed into stack
20 pushed into stack
30 pushed into stack
Stack elements: 30 20 10 
Top element is: 30
30 popped from stack
Stack elements: 20 10 
```

---

### Task 2: Demonstrate Stack Overflow

```cpp
#include <iostream>
using namespace std;

#define SIZE 3

int main() {
    int stack[SIZE], top = -1;
    int values[] = {10, 20, 30, 40};

    for (int i = 0; i < 4; i++) {
        if (top == SIZE - 1) {
            cout << "Stack Overflow! Cannot push " << values[i] << endl;
        } else {
            stack[++top] = values[i];
            cout << "Pushed: " << values[i] << endl;
        }
    }
    return 0;
}
```
**Sample Output:**
```text
Pushed: 10
Pushed: 20
Pushed: 30
Stack Overflow! Cannot push 40
```

---

### Task 3: Demonstrate Stack Underflow

```cpp
#include <iostream>
using namespace std;

int main() {
    int stack[3], top = -1;

    // Pushing one element
    stack[++top] = 100;
    cout << "Popped: " << stack[top--] << endl;

    // Attempting to pop when stack is empty
    if (top == -1) {
        cout << "Stack Underflow! Cannot pop from an empty stack.\n";
    }
    return 0;
}
```
**Sample Output:**
```text
Popped: 100
Stack Underflow! Cannot pop from an empty stack.
```

---

### Task 4: Display the TOP Element Using Peek Operation

```cpp
#include <iostream>
using namespace std;

int main() {
    int stack[5] = {5, 15, 25};
    int top = 2;

    if (top == -1) {
        cout << "Stack is empty.\n";
    } else {
        cout << "TOP element using Peek: " << stack[top] << endl;
    }
    return 0;
}
```
**Sample Output:**
```text
TOP element using Peek: 25
```

---

### Task 5: Menu-Driven C++ Program for Push, Pop, Peek, and Display

```cpp
#include <iostream>
using namespace std;

#define MAX 5
int stack[MAX], top = -1;

void push() {
    int val;
    if (top == MAX - 1) {
        cout << "Stack Overflow!\n";
        return;
    }
    cout << "Enter value to push: ";
    cin >> val;
    stack[++top] = val;
}

void pop() {
    if (top == -1) {
        cout << "Stack Underflow!\n";
        return;
    }
    cout << "Popped element: " << stack[top--] << endl;
}

void peek() {
    if (top == -1) cout << "Stack is empty.\n";
    else cout << "Top element: " << stack[top] << endl;
}

void display() {
    if (top == -1) {
        cout << "Stack is empty.\n";
        return;
    }
    cout << "Stack: ";
    for (int i = top; i >= 0; i--) cout << stack[i] << " ";
    cout << endl;
}

int main() {
    int choice;
    do {
        cout << "\n1.Push  2.Pop  3.Peek  4.Display  5.Exit\nChoice: ";
        cin >> choice;
        switch (choice) {
            case 1: push(); break;
            case 2: pop(); break;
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
1.Push  2.Pop  3.Peek  4.Display  5.Exit
Choice: 1
Enter value to push: 50
1.Push  2.Pop  3.Peek  4.Display  5.Exit
Choice: 3
Top element: 50
1.Push  2.Pop  3.Peek  4.Display  5.Exit
Choice: 5
```

---

### Task 6: Implement a Stack of Integers Using an Array

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[10], top = -1;
    // Push integers
    arr[++top] = 11;
    arr[++top] = 22;
    arr[++top] = 33;

    cout << "Integer Stack Elements (Top to Bottom): ";
    for (int i = top; i >= 0; i--) {
        cout << arr[i] << " ";
    }
    cout << endl;
    return 0;
}
```
**Sample Output:**
```text
Integer Stack Elements (Top to Bottom): 33 22 11 
```

---

### Task 7: Reverse a String Using Stack

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

int main() {
    string str = "COER";
    stack<char> s;

    for (char c : str) s.push(c);

    string reversed = "";
    while (!s.empty()) {
        reversed += s.top();
        s.pop();
    }

    cout << "Original String: " << str << endl;
    cout << "Reversed String: " << reversed << endl;
    return 0;
}
```
**Sample Output:**
```text
Original String: COER
Reversed String: REOC
```

---

### Task 8: Check Balanced Parentheses Using Stack

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

bool isBalanced(string expr) {
    stack<char> s;
    for (char ch : expr) {
        if (ch == '(' || ch == '{' || ch == '[') {
            s.push(ch);
        } else if (ch == ')' || ch == '}' || ch == ']') {
            if (s.empty()) return false;
            char top = s.top();
            s.pop();
            if ((ch == ')' && top != '(') ||
                (ch == '}' && top != '{') ||
                (ch == ']' && top != '[')) {
                return false;
            }
        }
    }
    return s.empty();
}

int main() {
    string expr = "{[()]}";
    if (isBalanced(expr))
        cout << expr << " -> Balanced Parentheses\n";
    else
        cout << expr << " -> Not Balanced\n";
    return 0;
}
```
**Sample Output:**
```text
{[()]} -> Balanced Parentheses
```

---

### Task 9: Convert an Infix Expression into Postfix Using Stack

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

int precedence(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;
}

string infixToPostfix(string infix) {
    stack<char> s;
    string postfix = "";

    for (char ch : infix) {
        if (isalnum(ch)) {
            postfix += ch;
        } else if (ch == '(') {
            s.push(ch);
        } else if (ch == ')') {
            while (!s.empty() && s.top() != '(') {
                postfix += s.top();
                s.pop();
            }
            if (!s.empty()) s.pop();
        } else {
            while (!s.empty() && precedence(s.top()) >= precedence(ch)) {
                postfix += s.top();
                s.pop();
            }
            s.push(ch);
        }
    }
    while (!s.empty()) {
        postfix += s.top();
        s.pop();
    }
    return postfix;
}

int main() {
    string infix = "A+B*(C-D)";
    cout << "Infix: " << infix << endl;
    cout << "Postfix: " << infixToPostfix(infix) << endl;
    return 0;
}
```
**Sample Output:**
```text
Infix: A+B*(C-D)
Postfix: ABCD-*+
```

---

### Task 10: Evaluate a Postfix Expression Using Stack

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

int evaluatePostfix(string exp) {
    stack<int> s;
    for (char ch : exp) {
        if (isdigit(ch)) {
            s.push(ch - '0');
        } else {
            int val2 = s.top(); s.pop();
            int val1 = s.top(); s.pop();
            switch (ch) {
                case '+': s.push(val1 + val2); break;
                case '-': s.push(val1 - val2); break;
                case '*': s.push(val1 * val2); break;
                case '/': s.push(val1 / val2); break;
            }
        }
    }
    return s.top();
}

int main() {
    string exp = "231*+9-";
    cout << "Postfix Expression: " << exp << endl;
    cout << "Evaluated Result: " << evaluatePostfix(exp) << endl;
    return 0;
}
```
**Sample Output:**
```text
Postfix Expression: 231*+9-
Evaluated Result: -4
```

---

### Task 11: Convert an Infix Expression into Prefix Using Stack

```cpp
#include <iostream>
#include <stack>
#include <algorithm>
#include <string>
using namespace std;

int precedence(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;
}

