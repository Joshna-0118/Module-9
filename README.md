# Module-9

# Name: Joshna.M
# Reference Number: 212225230118

# EXP NO: 11 – C Program to Display Stack Elements Using an Array
# Aim
To write a C program to display stack elements using an array.

# Algorithm:
1. Declare an array to represent the stack.
2. Initialize the top variable to -1.
3. Insert elements into the stack.
4. Check whether the stack is empty.
5. Display all elements from top to bottom.
6. Stop the program.
   
# Program
```
#include <stdio.h>
#define SIZE 5
int stack[SIZE];
int top = -1;
void push(int value)
{
    if (top == SIZE - 1)
        printf("Stack Overflow\n");
    else
        stack[++top] = value;
}
void display()
{
    int i;
    if (top == -1)
        printf("Stack is Empty\n");
    else
    {
        printf("Stack elements are:\n");
        for (i = top; i >= 0; i--)
            printf("%d\n", stack[i]);
    }
}
int main()
{
    push(10);
    push(20);
    push(30);
    push(40);
    display();
    return 0;
}
```
# Output

<img width="796" height="222" alt="image" src="https://github.com/user-attachments/assets/364d1681-ffa1-41f5-99bb-c0fb1eda17f9" />

# Result
Thus, the program to display stack elements using an array is verified successfully.

# EXP NO: 12 – C Program to Push the Given Element into a Stack Using Array
# Aim
To create a C program to push the given element into a stack using an array.

# Algorithm
1. Declare an array to represent the stack.
2. Initialize the top variable to -1.
3. Define the push function.
4. Check whether the stack is full.
5. If space is available, increment top and insert the element.
6. Display the inserted elements.
7. Stop the program.
   
# Program
```
#include <stdio.h>
#define SIZE 5
float stack[SIZE];
int top = -1;
void push(float value)
{
    if (top == SIZE - 1)
        printf("Stack Overflow\n");
    else
    {
        top++;
        stack[top] = value;
        printf("%.2f pushed into stack\n", value);
    }
}
int main()
{
    push(10.5);
    push(20.5);
    push(30.5);
    return 0;
}
```
# Output

<img width="824" height="216" alt="image" src="https://github.com/user-attachments/assets/b9eaa345-0737-4229-9c22-1e64559522b5" />

# Result
Thus, the program to push the given element into a stack using an array is verified successfully.

# EXP NO: 13 – C Program to Display Queue Elements Using Array
# Aim
To write a C program to display queue elements using an array.

# Algorithm
1. Declare an array to represent the queue.
2. Initialize front and rear to -1.
3. Insert elements into the queue.
4. Define the display function.
5. Check whether the queue is empty.
6. Display all elements from front to rear.
7. Stop the program.
   
# Program
```
#include <stdio.h>
#define SIZE 5

int queue[SIZE];
int front = -1, rear = -1;

void enqueue(int value)
{
    if (rear == SIZE - 1)
        printf("Queue is Full\n");
    else
    {
        if (front == -1)
            front = 0;

        queue[++rear] = value;
    }
}

void display()
{
    int i;

    if (front == -1)
        printf("Queue is Empty\n");
    else
    {
        printf("Queue elements are:\n");
        for (i = front; i <= rear; i++)
            printf("%d ", queue[i]);
    }
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);
    enqueue(40);

    display();

    return 0;
}
```
# Output

<img width="791" height="197" alt="image" src="https://github.com/user-attachments/assets/1c4b4619-5fae-4712-871b-753fde2f422f" />

# Result
Thus, the program to display queue elements using an array is verified successfully.

# EXP NO: 14 – C Program to Insert Elements in Queue Using Array
# Aim:
To write a C program to insert elements in a queue using an array.

# Algorithm
1. Declare an array to represent the queue.
2. Initialize front and rear to -1.
3. Define the enqueue function.
4. Check whether the queue is full.
5. If the queue is empty, initialize front to 0.
6. Increment rear and insert the given element.
7. Display the inserted elements.
8. Stop the program.
   
# Program
```
#include <stdio.h>
#define SIZE 5
float queue[SIZE];
int front = -1, rear = -1;
void enqueue(float value)
{
    if (rear == SIZE - 1)
        printf("Queue Overflow\n");
    else
    {
        if (front == -1)
            front = 0;
        rear++;
        queue[rear] = value;
        printf("%.2f inserted into queue\n", value);
    }
}
int main()
{
    enqueue(10.5);
    enqueue(20.5);
    enqueue(30.5);
    enqueue(40.5);
    return 0;
}
```
# Output

<img width="830" height="246" alt="image" src="https://github.com/user-attachments/assets/358a6a41-2675-49e8-86b6-ff8463313a61" />

# Result
Thus, the program to insert elements in a queue using an array is verified successfully.

# EXP NO: 15 – C Function to Delete Elements in Queue Using Array
# Aim
To create a function in C that deletes an element from a queue implemented using an array.

# Algorithm
1. Check whether the queue is empty (front == -1).
2. If empty, display "Queue is Empty".
3. Otherwise, display the element at the front.
4. Increment the front pointer.
5. If front becomes greater than rear, reset both to -1.
6. Stop the function.
   
# Program
```
#include <stdio.h>
#define SIZE 5
int queue[SIZE];
int front = -1, rear = -1;
void enqueue(int value)
{
    if (rear == SIZE - 1)
        printf("Queue is Full\n");
    else
    {
        if (front == -1)
            front = 0;

        queue[++rear] = value;
    }
}
void dequeue()
{
    if (front == -1)
        printf("Queue is Empty\n");
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;
        if (front > rear)
        {
            front = -1;
            rear = -1;
        }
    }
}
int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);
    dequeue();
    dequeue();
    return 0;
}
```
# Output

<img width="816" height="206" alt="image" src="https://github.com/user-attachments/assets/ea986db2-5a14-4487-8df3-e37618c6490a" />

# Result
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
