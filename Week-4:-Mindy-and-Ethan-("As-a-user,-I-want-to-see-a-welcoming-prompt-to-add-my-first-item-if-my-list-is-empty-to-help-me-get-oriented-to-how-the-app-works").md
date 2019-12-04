# AC:
> _The list view, when there are no items to display, should show a prompt (e.g., a button) for the user to add their first item_

## Initial Notes:
* We agreed to code together on 12-4 via Zoom.
* Gist of approach: A function to check Firebase (or check state?) to see if the list is empty. A conditional to display a message (A component or route of its own, or just a pop up, like an alert?) A button, for sure. Maybe the conditional can just look to see if there is a li?