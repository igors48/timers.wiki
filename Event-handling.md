## Touchscreen events
type: up/down/move   
coords: global screen coords

The producer put those events in the bounded queue.  
The consumer peeks the event from the queue and sends it to the handler.

## Component events
For the beginning, only onClick events are handled.   
Each component has a pointer to a function that should be called in case of an onClick event.
 
 