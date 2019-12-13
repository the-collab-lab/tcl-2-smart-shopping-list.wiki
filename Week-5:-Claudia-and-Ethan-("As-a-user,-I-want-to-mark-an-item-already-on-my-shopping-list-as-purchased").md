# AC:

> * _User is able to tap a checkbox or similar UI element to mark an item in the list as purchased_
> * _Item should be shown as checked for 24 hours after the purchase is made (i.e. we assume the user does not need to buy the item again for at least 1 day)_

## Initial Notes:
* Buttons to mark purchased status seems simple. Will we interact with Firebase to store the property for each item, and if so, how?
* Once we have that property tracked for each item, it seems like it will be easy to leave it checked for 24 hours. But what if the user wants to manually uncheck it?
* What happens after the 24 hours? Does the item get deleted? Unchecked? Their numberOfDays countdown starts?
* Created new branch, "ce-eb-mark-item-purchased", and left rough notes about a possible approach
* Should we put our logic in the FetchItems.js component, or in a separate component? How long/confusing will it be if it is mixed in with the code we already have?

## Clarified Goals for the Week:
Create a way to allow user to mark item as purchased, and keep the item marked for 24 hours. After 24 hours item should become unmarked but should remain on the list.

## 12/11 
* Decided on UI
* Implemented other team's code to gain access to DB
* Added useEffect hook to check whether it has been 24 hours since the purchased time stamp. This may or may not be a good idea. 
* Can't use state to denote whether an item is purchased because every time page is refreshed state resets to initial
* Also, possibly can't use state because each individual item would need a different state (I believe). So we need an alternative...
* Question: what is the best way to iterate through our items? Do we have access to an array with each of them, so that we can individually toggle the style, instead of changing every item on the page?
* Question: Is it acceptable to wait for a re-render to uncheck an item? I.E., if the user had a the app open without rendering again it wouldn't un-check until a "reload."

## 12/12
* Faced down some firebase errors, tried to understand the other team's new changes...lots of challenges!
* Claudia will push a version of the branch with elements from the other teams code so we don't redo work they've done. 
* Ethan will pull that version and add two updated functions to try to write to the db.
* We'll try to work with the coaches and the other team in the next couple of days to sort through which hooks to utilize!


## Resources:
* I (Ethan) hadn't seen @param used in code before, so I found [this](https://jsdoc.app/tags-param.html#:~:targetText=The%20%40param%20tag%20provides%20the,the%20parameter%20you%20are%20documenting.&targetText=The%20parameter%20type%20can%20be,another%20symbol%20in%20your%20code.) to explain it in the docs.
* [This](https://webcache.googleusercontent.com/search?q=cache:Pg4jWFhY8SwJ:https://firebase.google.com/docs/firestore/query-data/get-data+&cd=2&hl=en&ct=clnk&gl=us), from the Firebase docs, explains how to use `.doc` 