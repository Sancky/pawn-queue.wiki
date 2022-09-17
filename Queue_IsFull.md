# Description
Check if the queue is full.

# Syntax
```PAWN
Queue_IsFull(queue)
```

# Example
```PAWN
new Queue:queue<5, 1000>;

Queue_InsertValue(queue, 5);
Queue_InsertValue(queue, 10);
Queue_InsertValue(queue, 15);
Queue_InsertValue(queue, 20);
Queue_InsertValue(queue, 25);

printf("Queue is full: %d", Queue_IsFull(queue));
``` 

# Returns
Returns true if the queue is full, otherwise false.