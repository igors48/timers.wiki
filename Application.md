## Components
1. State
2. Event handlers
3. Render
4. Background task (optional) 
## High-level interface
* `activate()` - makes application active. Resumes the background task if needed. Only one application can be active.  
* `deactivate()` - makes application inactive. Pauses the background task if needed.   
### State
Set of internal application data.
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
