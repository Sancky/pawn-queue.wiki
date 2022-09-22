# Description
Remove the front (first) value from a queue.

# Syntax
```PAWN
Queue_RemoveFrontValue(queue)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 5);
Queue_InsertValue(queue, 10);
Queue_InsertValue(queue, 15);

Queue_RemoveFrontValue(queue);
``` 

# Returns
Returns the removed value, otherwise INVALID_QUEUE_VALUE.