## Three components
1. State
2. Event handlers
3. Render
### State
Composition of watch state and set of internal application data.
### Event handlers
Handler modifies the application state.  
The handler returns true if the state is changed.  
The handler returns false if the state is not changed.  
### Render
Display the current application state on the display.  
Render function returns suggested delay to the next render call.  
Render function can return 0 - it means - call on state change.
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