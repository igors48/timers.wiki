# Launch
The `main` function has an array of all available applications - `applications`.  
The `main` function creates
* `ApplicationManager(applications)`
* `Tiler(applicationManager)`
* `TouchscreenListener(tiler)`  

The `main` function activates the first application from `applications`.  
# Application activation
The `ApplicationManager` finds needed `application` in the `applications`.  
The `ApplicationManager calls `activate` function of the `application`.  
The `ApplicationManager` sends the `application` to the `Tiler`.  
The `Tiler` asks the `application` about the active tile and renders it.   
# Application deactivation
# Touchscreen events handling
# Switch application's tile
