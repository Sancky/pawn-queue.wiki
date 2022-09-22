# Description
Get the back (last) value from an queue.

# Syntax
```PAWN
Queue_GetBackValue(queue)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 2);
Queue_InsertValue(queue, 3);
Queue_InsertValue(queue, 4);

printf("Queue last value is %d.", Queue_GetBackValue(queue));
``` 

# Returns
Returns the back (last) value from the queue, otherwise INVALID_QUEUE_VALUE.