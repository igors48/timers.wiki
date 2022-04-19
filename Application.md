# Watch API and System API
Provides access to watch functions.    
# Watch supervisor
Controls the power life cycle of the watch.    
# Application supervisor
Controls which application is active at the moment.
Manages switches between applications.     
# Tile supervisor
Controls which tile is active at the moment.  
Calls the Application manager if a change application is needed.
* `setActiveTile` - sets tile as active and renders it in the force mode.  
* `render` - renders changed or everything in case force mode.
* `findComponent` - finds component which contains specific coordinates.  
### Tile order
`Up` <-> `Down` - switch application.  
`Left` <-> `Right` - switch application's tile.    
# Touchscreen listener
Controls touchscreen events. 
1. Detects touchscreen event.
1. Asks the tile manager to find a target component and calls its event handler. If no target component, then tile is target.
2. Component calls event handler.
3. Component event handler return tile event handler result.
4. If the component event handler return `render` as the result - then call Tile supervisor render.        
# Application
1. Application state
2. Application event handlers
3. Tiles 
4. Background task (optional) 
### High-level interface
* `activate()` - makes application active. Set default tile as active. Resumes the background task if needed. Only one application can be active.  
* `deactivate()` - makes application inactive. Pauses the background task if needed.  
### Modes
* active - receives touch-screen and button events. Draws its own UI.  
* inactive - does nothing
### Application state
Set of internal application data. Can be updated only by event handlers.
### Application event handlers
The event handler modifies the application state.  
The event handler can return the following values
* `activate` - application should be activated.
* `update` - need to call render.
* `deactivate` - application should be deactivated. 
* `noop` - no action needed. 
# Tile
Application state + Tile state + Tile event handlers


Event handler can return following
* `noop` - no operation needed.  
* `update` - need to call render.
# Background task 
FreeRTOS task for serving background activities of the application. Calls application event handler(s).   
  

