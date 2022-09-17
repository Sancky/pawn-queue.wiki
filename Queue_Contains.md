# Description
Check if an value exists in a queue.

# Syntax
```PAWN
Queue_Contains(queue, value)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 5);
Queue_InsertValue(queue, 10);
Queue_InsertValue(queue, 15);

printf("Queue have the element 20: %d", Queue_Contains(queue, 20));
``` 

# Returns
Returns true if value exists, otherwise false.