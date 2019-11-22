# Acceptance Criteria and Instructions:

> A shopping list consists of a set of items associated with a user’s token. Tokens can be shared with other users to allow them to co-manage a given list. Creating a new list consists of the following:

> 1. Generate a new, unique token
> 2. Save the token to localStorage
> 3. Show the user the list view

> The following script can be used to generate a suitable token: https://gist.github.com/segdeha/21a42618ce5a54916c5b58d36ec2992e

## Initial Notes:
* We started this part of the project after our conference call with the whole team on 11-17-19
* We agreed to research and practice for a couple of days, and code together on Wednesday!

## Notes after AC completion:
* File was created containing Andrew's script to generate token
* GetToken component was created which contains a button with onButtonClickHandler which runs the getToken() function and stores the generated token to local storage & reloads browser
* AddItem component: Firestore document storage structure updated so that each new input will be added to a doc with token as its name.
* FetchItems component: FireStoreCollection path updated based on the new database structure
*App component: conditional rendering implement that checks whether there is an existing token in local storage
*Other tweaks made so that the app structure resembles the live app.

## Useful Resources:
* [General overview of using local storage](https://www.youtube.com/watch?v=T9GWHFDcELQ)
* [Promising Medium Article](https://medium.com/better-programming/building-basic-react-authentication-e20a574d5e71)
* [Adding data to Cloud Firestore](https://firebase.google.com/docs/firestore/manage-data/add-data)

## Learning React:
* [React Hooks](https://reactjs.org/docs/hooks-intro.html)
* [Conditional Rendering](https://reactjs.org/docs/conditional-rendering.html)


***

***



_(rough sketch of game-plan: 1. add andrew's script to our project, import it into our home page component. 2. have a button the user can click that will run getToken() 3. save the resulting token, ie localStorage.set('token', {token}) 4. that token is more specifically associated with a **_list_** than with a particular user 5. only show a certain list if the user already has that token saved in their local storage? 6. revise this plan lol )_
