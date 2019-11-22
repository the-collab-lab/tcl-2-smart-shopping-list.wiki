# Joining a List
* User enters an existing token
  * Show an error if the token does not exist
  * Allow them to try again or start a new list
* Save the token to localStorage
* Show the user the existing list

## AC
On the onboarding screen, the user can tap to reveal a field where they can enter an existing token.
Entering the token and hitting submit saves the token to localStorage, effectively giving them joint control of the list.

## Notes
* In the iNeedToBuy.xyz example app - there's a "join existing list" link on the original home page
* Will need a "Join" page. 
* A field to enter token on join page
* Will need an error page with links
* Will need to edit path in fetchItems and addItem

## Testing
* The 'happy path'

## Accessibility

## Notes from 11/18/19: 
Potentially use a collection within a collection on firebase => path to the collection for a particular token. We're going to study up on localStorage (how to save to & retrieve from). Study up on testing particular pieces of this. 

## Resources
[Testing examples with Cypress](https://github.com/cypress-io/cypress-example-kitchensink/blob/master/cypress/integration/examples/local_storage.spec.js)