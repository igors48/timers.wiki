# Watch API and System API
Provides access to watch functions  
# Watch supervisor
Controls power life cycle of the watch  
3. Application supervisor.  
4. Tile supervisor.  
5. Touchscreen listener.  
## Components
1. Application state
2. Application event handlers
3. Tiles 
4. Background task (optional) 
## High-level interface
* `activate()` - makes application active. Set default tile as active. Resumes the background task if needed. Only one application can be active.  
* `deactivate()` - makes application inactive. Pauses the background task if needed.  
## Modes
* active - receives touch-screen and button events. Draws its own UI.  
* inactive - does nothing
## Application state
Set of internal application data. Can be updated only by event handlers.
## Application event handlers
The event handler modifies the application state.  
The event handler can return the following values
* `activate` - application should be activated.
* `update` - need to call render.
* `deactivate` - application should be deactivated. 
* `noop` - no action needed.
## Tile controller
Calls the Application manager if a change application is needed.
* `setActiveTile` - sets tile as active and renders it in the force mode.  
* `render` - renders changed or everything in case force mode.  
## Tile
Application state + Tile state + Tile event handlers
### Tile order
`Up` <-> `Down` - switch application.  
`Left` <-> `Right` - switch application's tile. 
### Event handling 
1. Tile manager finds target component and calls its event handler.
2. Component calls tile event handler.
3. Component event handler return tile event handler result.  

Event handler can return following
* `noop` - no operation needed.  
* `update` - need to call render.
## Background task 
FreeRTOS task for serving background activities of the application. Calls application event handler(s).   
## Application manager
Controls which application is active at the moment.  
## Clock application
Default application. Becomes active after the watch started.
### State
hours
minutes
seconds
### Event handlers
tick - uses Watch API to get current values for hours, minutes, and seconds.
### Render
Compares current values for hours, minutes, and seconds with previous ones. Renders changed.
### Background task 
calls tick each 250ms
## Timer application
## Calculator application
