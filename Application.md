## Components
1. State
2. Event handlers
3. Render
4. Background task (optional) 
## High-level interface
* `activate()` - makes application active. Resumes the background task if needed. Only one application can be active.  
* `deactivate()` - makes application inactive. Pauses the background task if needed.  
## Modes
* active - receives touch-screen and button events. Draws its own UI.  
* inactive - does nothing
## State
Set of internal application data. Can be updated only by event handlers.
## Event handlers
The event handler modifies the application state.  
The event handler can return the following values
* `activate` - application should be activated.
* `render` - application UI should be rendered.
* `deactivate` - application should be deactivated. Clock application becomes active.
* `noop` - no action needed.
## Render
Display the current application state on the display.  
Called on state change. 
Render should not change the application state.  
## Application manager
Controls which application is active at the moment.  
Calls render function of the active application.
## Watch state observer
Updates watch state and generate onChange events.  
## Clock application
## Timer application
