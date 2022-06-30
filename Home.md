# Documentation
## getFriendDistance(username)
Returns the “degrees of separation” between the specified user and the current user.
Any user is some “degrees of separation” from another user. For example, if they are friends, the distance is one, and if they are friends of friends, the distance is two. This function returns the distance from the specified user to the current user. If there is no connection between the users, then it returns NaN.

## parameters:
### username 
Type: String
Username of the user to get the distance from

## Returns:
Type: Number
Number of degrees of separation between the users
# Information from the Developer Team

## SafeMode(enable)
Enables or disables safe mode, depending on the parameter that is passed in. No return value.
## getPremiumMode()
Gets whether the user has paid for premium mode.
## setTimeout(timeout)
Sets the time to wait for a response before timing out. The parameter value is in milliseconds.
 
## newEvent(calendarId)
Creates a new event for the specified calendar with the ID passed in as the parameter. calendarId is a number. Returns the ID for the new event, which will be a number.
## getDirections(latitude, longitude, directionsCallback)
Latitude and longitude are numbers (degrees) for the destination location. directionsCallback is a function that is called when the directions come back from the serve r. It has a string parameter called directions which contains the directions on how to get from the current location to the destination location.
(Hint: use bold to refer to any function and variable names.)
## createTransaction(amount)
Creates a new transaction, where the amount parameter is a number in the default currency. Returns the new transaction ID, which is a String. Other functions that developers might be interested in are getTransaction and deleteTransactio

# Answers 
## safeMode(enable)
Enables or disables safe mode.
## Parameters: • enable
Type: Boolean
true to enable safe mode; false to disable safe mode.
(Note: you could also write “Whether to enable safe mode” for the parameter. I like the true/false version for this one because enabling and disabling are two distinct actions, so it’s good to spell it out. Because of the semicolon, I put a period at the end.)
## getPremiumMode()
Returns whether the user has paid for premium mode.
Returns:
Type: Boolean
true if the user has paid for premium mode; otherwise, false.
## setTimeout(timeout)
Sets the time to wait for a response before timing out.
Parameters:
timeout
Type: Number
Time to wait for a response before timing out, in milliseconds

## newEvent(calendarId)
Creates a new event for the specified calendar.
## Parameters:
• calendarId
Type: Number
The ID of the calendar
Returns:
Type: Number
The ID of the new event

## getDirections(latitude, longitude, directionsCallback)
Returns the directions from the current location to the destination location.
## Parameters:
### latitude
Type: Number
Latitude of the destination, in degrees
### longitude Type: Number
Longitude of the destination, in degrees
### directionsCallback 
Type: function

Called when the directions are returned from the server. Contains a String parameter named directions, which has the directions on how to get from the current location to