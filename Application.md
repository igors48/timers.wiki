## Components of the application
1. State
2. Event handlers
3. Render
4. Background task (optional) ??? can be always run or only if the application is active ???
### State
Composition of watch state and set of internal application data.
#### Update state from event handler
if the event handler returns true - the render function is called
#### Update state from background task
background task also can call an event handler
### Event handlers
Handler modifies the application state.  
The handler returns true if the state is changed. ??? activate, update, deactivate, noop ??? 
The handler returns false if the state is not changed.  
### Render
Display the current application state on the display.  
Called on state change. 
Render cant change the state.  
## Can be
* active
* inactive
### Active application
* receives touch-screen and button events
* draws its own UI
## Application manager
Controls which application is active at the moment.  
Calls render function of the active application.
## Watch state observer
Updates watch state and generate onChange events.  
## Clock application
## Timer application
