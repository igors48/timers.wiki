Each subsystem of the watch should be used by their API.   
APIs are mapped according to how the watch library does it (for example `getTouch`, for some reason, inside the Watch API). 
# API list
### Watch APIs
* Power
* RTC
* Watch
* TFT
### System API
* System

### header file  
name is equals to API name  
no watch or freertos specific here. we should be able to use it in the native env   
standard C types only  
declares all the needed typedefs for API functions  
declares the struct `<ApiName>Api` with all available API functions  
declares all the needed data structs  
declares default factory function for the API  
### source file  
name is equals to API name  
### test mock  
