# Description
Insert an value in a queue.

# Syntax
```PAWN
Queue_InsertValue(queue, value)
```

# Example
```PAWN
new Queue:queue<10, 1000>;

Queue_InsertValue(queue, 1);
Queue_InsertValue(queue, 5);
``` 

# Returns
Returns true for success, otherwise false.