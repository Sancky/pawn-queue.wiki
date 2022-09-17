# Description
Clear an queue.

# Syntax
```PAWN
Queue_Clear(queue)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 5);
Queue_InsertValue(queue, 10);
Queue_InsertValue(queue, 15);

Queue_Clear(queue);
``` 

# Returns
Returns true for success, otherwise false.