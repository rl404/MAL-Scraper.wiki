## Method
All method will return an `array` of result if success or a string of message if error or failed.

Method can be separated into 6 general functions:

Function | Description
--- | ---
General | Get general information that is shown in the main page.
Additional Information | Get additional/more detail information from desired topic.
List | Get list of all name of the desired category.
Search | Get list of result from searching particular category.
Seasonal | Get list of seasonal anime from desired season and year.
Top List | Get list of top anime or manga of desired category.
User | Get user profile information.

_*Detail of all methods can be accessed from the sidebar_

## Response
If you turn on the `to_api` function, all methods will return a json type with this format:

Key | Description
--- | ---
status | Status result after calling the method ([list of status](#status-list))
status_message | Description message of the status result 
data | The actual return data after calling the method (in json format)

#### Status List
Status | Description
--- | ---
200 | Success.
400 | Bad request. Usually in **search** method, when the query search length is less than 3.
403 | Forbidden. If you are using `getUserList()` and the user list is private. There is nothing you can do except ask the user to set their list to public.
404 | Page not found. Page you request from doesn't exist in MyAnimeList. (example: [this](https://myanimelist.net/anime/2)) Try checking the parameter you send to the method if it's actually exist in MyAnimeList.
