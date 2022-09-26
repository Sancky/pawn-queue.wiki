# Description
Check if the queue is empty.

# Syntax
```PAWN
Queue_IsEmpty(queue)
```

# Example
```PAWN
new Queue:queue<5>;

printf("Queue is empty: %d", Queue_IsEmpty(queue));
``` 

# Returns
Returns true if the queue is empty, otherwise false.