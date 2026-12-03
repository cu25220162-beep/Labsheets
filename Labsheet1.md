# Data Structures Lab - Lab Sheet 01
**Topic:** One-dimensional array operations (sum, reverse, maximum element, sorting)  
**Course:** B. Tech. (AI&ML) – 3rd Sem. | **Session:** 2026-27

---

### Task 1: Sum of Odd and Even Elements in an Array

```c
#include <stdio.h>

int main() {
    int n, sumEven = 0, sumOdd = 0;

    printf("Enter the number of elements: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid array size.\n");
        return 1;
    }

    int arr[n];
    printf("Enter %d elements: ", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
        // Check even and odd numbers
        if (arr[i] % 2 == 0) {
            sumEven += arr[i];
        } else {
            sumOdd += arr[i];
        }
    }

    printf("SumEven=%d SumOdd=%d\n", sumEven, sumOdd);
    return 0;
}
```
**Sample Output:**
```text
Enter the number of elements: 5
Enter 5 elements: 1 2 3 4 5
SumEven=6 SumOdd=9
```

---

### Task 2: Sum of Two Unequal Sized Arrays into a Third Array

```c
#include <stdio.h>

int main() {
    int n1, n2;

    printf("Enter size of first array: ");
    scanf("%d", &n1);
    int A[n1];
    printf("Enter %d elements for first array: ", n1);
    for (int i = 0; i < n1; i++) scanf("%d", &A[i]);

    printf("Enter size of second array: ");
    scanf("%d", &n2);
    int B[n2];
    printf("Enter %d elements for second array: ", n2);
    for (int i = 0; i < n2; i++) scanf("%d", &B[i]);

    int maxSize = (n1 > n2) ? n1 : n2;
    int Sum[maxSize];

    for (int i = 0; i < maxSize; i++) {
        int valA = (i < n1) ? A[i] : 0;
        int valB = (i < n2) ? B[i] : 0;
        Sum[i] = valA + valB;
    }

    printf("Sum[] = {");
    for (int i = 0; i < maxSize; i++) {
        printf("%d%s", Sum[i], (i < maxSize - 1) ? "," : "");
    }
    printf("}\n");

    return 0;
}
```
**Sample Output:**
```text
Enter size of first array: 5
Enter 5 elements for first array: 1 2 3 4 5
Enter size of second array: 7
Enter 7 elements for second array: 2 4 6 8 10 12 14
Sum[] = {3,6,9,12,15,12,14}
```

---

### Task 3: Print the Reverse of an Array

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter the number of elements: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid array size.\n");
        return 1;
    }

    int arr[n];
    printf("Enter %d elements: ", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Reversed Array: ");
    for (int i = n - 1; i >= 0; i--) {
        printf("%d ", arr[i]);
    }
    printf("\n");

    return 0;
}
```
**Sample Output:**
```text
Enter the number of elements: 5
Enter 5 elements: 1 2 3 4 5
Reversed Array: 5 4 3 2 1
```

---

### Task 4: Print kth Smallest and kth Largest Element of an Array

```c
#include <stdio.h>

void sortArray(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

int main() {
    int n, k;
    printf("Enter number of elements: ");
    scanf("%d", &n);

    int arr[n];
    printf("Enter %d distinct elements: ", n);
    for (int i = 0; i < n; i++) scanf("%d", &arr[i]);

    printf("Enter value of k: ");
    scanf("%d", &k);

    if (k <= 0 || k > n) {
        printf("Invalid value of k.\n");
        return 1;
    }

    sortArray(arr, n);

    printf("%dnd Smallest=%d %dnd Largest=%d\n", k, arr[k - 1], k, arr[n - k]);
    return 0;
}
```
**Sample Output:**
```text
Enter number of elements: 5
Enter 5 distinct elements: 1 2 3 4 5
Enter value of k: 2
2nd Smallest=2 2nd Largest=4
```

---

### Task 5: Union and Intersection of Two Arrays

```c
#include <stdio.h>

int main() {
    int n1, n2;
    printf("Enter size of first array: ");
    scanf("%d", &n1);
    int A[n1];
    printf("Enter %d elements: ", n1);
    for (int i = 0; i < n1; i++) scanf("%d", &A[i]);

    printf("Enter size of second array: ");
    scanf("%d", &n2);
    int B[n2];
    printf("Enter %d elements: ", n2);
    for (int i = 0; i < n2; i++) scanf("%d", &B[i]);

    // Union
    printf("Union=");
    for (int i = 0; i < n1; i++) {
        printf("%d,", A[i]);
    }
    for (int i = 0; i < n2; i++) {
        int found = 0;
        for (int j = 0; j < n1; j++) {
            if (B[i] == A[j]) {
                found = 1;
                break;
            }
        }
        if (!found) {
            printf("%d,", B[i]);
        }
    }

    // Intersection
    printf("\b \nIntersection=");
    int first = 1;
    for (int i = 0; i < n1; i++) {
        for (int j = 0; j < n2; j++) {
            if (A[i] == B[j]) {
                if (!first) printf(",");
                printf("%d", A[i]);
                first = 0;
                break;
            }
        }
    }
    printf("\n");

    return 0;
}
```
**Sample Output:**
```text
Enter size of first array: 5
Enter 5 elements: 1 2 3 4 5
Enter size of second array: 5
Enter 5 elements: 2 4 6 8 10
Union=1,2,3,4,5,6,8,10 
Intersection=2,4
```

---

### Task 6: Find Duplicate Elements in an Array

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter number of elements: ");
    scanf("%d", &n);

    int arr[n], visited[n];
    printf("Enter %d elements: ", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
        visited[i] = 0;
    }

    printf("Duplicate elements: ");
    for (int i = 0; i < n; i++) {
        if (visited[i] == 1) continue;

        int count = 1;
        for (int j = i + 1; j < n; j++) {
            if (arr[i] == arr[j]) {
                visited[j] = 1;
                count++;
            }
        }
        if (count > 1) {
            printf("%d ", arr[i]);
        }
    }
    printf("\n");

    return 0;
}
```
**Sample Output:**
```text
Enter number of elements: 6
Enter 6 elements: 1 4 3 4 5 1
Duplicate elements: 1 4
```

---

### Task 7: Check Whether One Array is a Subset of Another Array

```c
#include <stdio.h>

int isSubset(int arr1[], int m, int arr2[], int n) {
    for (int i = 0; i < n; i++) {
        int found = 0;
        for (int j = 0; j < m; j++) {
            if (arr2[i] == arr1[j]) {
                found = 1;
                break;
            }
        }
        if (!found) return 0;
    }
    return 1;
}

int main() {
    int m, n;
    printf("Enter size of Arr1: ");
    scanf("%d", &m);
    int arr1[m];
    printf("Enter %d elements for Arr1: ", m);
    for (int i = 0; i < m; i++) scanf("%d", &arr1[i]);

    printf("Enter size of Arr2: ");
    scanf("%d", &n);
    int arr2[n];
    printf("Enter %d elements for Arr2: ", n);
    for (int i = 0; i < n; i++) scanf("%d", &arr2[i]);

    if (isSubset(arr1, m, arr2, n)) {
        printf("Yes\n");
    } else {
        printf("No\n");
    }

    return 0;
}
```
**Sample Output:**
```text
Enter size of Arr1: 6
Enter 6 elements for Arr1: 11 1 13 21 3 7
Enter size of Arr2: 4
Enter 4 elements for Arr2: 11 3 7 1
Yes
```

---

### Task 8: Find the First Repeating Element in an Array

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter number of elements: ");
    scanf("%d", &n);

    int arr[n];
    printf("Enter %d elements: ", n);
    for (int i = 0; i < n; i++) scanf("%d", &arr[i]);

    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if (arr[i] == arr[j]) {
                printf("First repeating element: %d\n", arr[i]);
                return 0;
            }
        }
    }

    printf("No repeating elements found.\n");
    return 0;
}
```
**Sample Output:**
```text
Enter number of elements: 7
Enter 7 elements: 10 5 3 4 3 5 6
First repeating element: 5
```
