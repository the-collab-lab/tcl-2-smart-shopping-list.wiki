# AC:

> * User is able to delete an item from the shopping list
> * This operation can be done either from the list of items or on the item detail page
> * Prompt the user to confirm that they really want to delete the item to prevent accidental deletions
> * Deletion should cause the associate record(s) in the database to be deleted

## Initial Notes and Questions:
* Branch name: mz-eb-delete-item
* "This operation can be done either from..." So, do we have to have an option on both, or can we pick one? The list page could get cluttered quickly, it might be best to have the option only on the 'item detail' view.
* Also created a token named "week 7 test" for troubleshooting this week.

## Resources:
* [Use window.confirm for pop-up](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm)