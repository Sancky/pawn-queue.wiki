# Description
Get the position of an element from an queue.

# Syntax
```PAWN
Queue_GetValuePos(queue, value)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 5);
Queue_InsertValue(queue, 10);
Queue_InsertValue(queue, 15);

printf("The position of the element 10 is %d.", Queue_GetValuePos(queue, 10));
``` 

# Returns
Returns the position of the element, otherwise INVALID_QUEUE_VALUE.