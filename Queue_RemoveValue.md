# Description
Remove an value from a queue.

# Syntax
```PAWN
Queue_RemoveValue(queue, value)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 5);
Queue_InsertValue(queue, 10);
Queue_InsertValue(queue, 15);

Queue_RemoveValue(queue, 10);
``` 

# Returns
Returns true for success, otherwise false.