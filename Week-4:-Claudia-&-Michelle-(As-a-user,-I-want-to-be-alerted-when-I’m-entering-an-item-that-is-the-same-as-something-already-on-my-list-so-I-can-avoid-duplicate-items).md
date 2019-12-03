AC:

* Show an error message if the user tries to submit a new item that has the exact same name as an existing item
* Show an error message if the user tries to submit a new item that has the same name as an existing item, where capitalization and punctuation have been normalized

12/3
Before item gets sent to db we are lower-casing the string, so only lower case items get saved. Wrote test to check if only lower case items were being listed on items page. 

Next up will be to normalize punctuation on item and then test that as well. After that we will check for any duplicate items on list and show an error message if there it is an duplicate item. In theory because we are normalizing item before it's sent to DB, we should be able catch any capitalization or punctuation differences. 