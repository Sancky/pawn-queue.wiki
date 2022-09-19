# Description
Initialise an queue array.

# Syntax
```PAWN
Queue_Init(queue)
```

# Example
```PAWN
new QueueArray:queue[5]<10, 1000>;

Queue_Init(queue);

Queue_InsertValue(queue[0], 1);
Queue_InsertValue(queue[0], 5);
Queue_InsertValue(queue[0], 10);
Queue_InsertValue(queue[0], 15);
``` 

# Returns
Returns always 1.

# Remarks
Use it only ONCE before first use of an queue array to work properly.