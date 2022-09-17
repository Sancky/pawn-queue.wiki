# Description
Get the elements count from an queue.

# Syntax
```PAWN
Queue_Count(queue)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 2);
Queue_InsertValue(queue, 3);
Queue_InsertValue(queue, 4);

printf("Queue have %d elements.", Queue_Count(queue));
``` 

# Returns
Returns the count of the elements from the queue.