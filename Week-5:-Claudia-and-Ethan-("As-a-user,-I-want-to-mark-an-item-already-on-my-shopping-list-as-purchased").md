# AC:

> * _User is able to tap a checkbox or similar UI element to mark an item in the list as purchased_
> * _Item should be shown as checked for 24 hours after the purchase is made (i.e. we assume the user does not need to buy the item again for at least 1 day)_

## Initial Notes:
* Buttons to mark purchased status seems simple. Will we interact with Firebase to store the property for each item, and if so, how?
* Once we have that property tracked for each item, it seems like it will be easy to leave it checked for 24 hours. But what if the user wants to manually uncheck it?
* What happens after the 24 hours? Does the item get deleted? Unchecked? Their numberOfDays countdown starts?
* Created new branch, "ce-eb-mark-item-purchased", and left rough notes about a possible approach
* Should we put our logic in the FetchItems.js component, or in a separate component? How long/confusing will it be if it is mixed in with the code we already have?