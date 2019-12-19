As a user, I want to view details of my purchases to better understand my purchase patterns #14

## AC:
From the shopping list, user can tap to enter a detailed view of the item
Detail view includes the following information:
Name of the item
Last purchased date
Estimated next purchase date
Number of times the item has been purchased

## 12/17/19: 
- Added `Link` to `li` for each item. 
- Styled `Link` to look like a button.
- Added dynamic routing to match with item ID

### Next steps:
- Hide 'view more' link unless hovered
- Fill in details for item details page

## 12/18/19:
- Added dynamic routing path
- Added all details in items details component
- Show/hide view more link

### Next steps:
- Play with styling to work with different size screens
- Write some tests

## 12/19/19:
- Added back button to ItemDetails component
- Adjusted CSS on list view to make it responsive

Accessibility might be fine? 

## Resources:
- [`useParams()` Explanation](https://reacttraining.com/blog/react-router-v5-1/#useparams)
- [Show hidden on hover CSS](https://stackoverflow.com/questions/31549280/show-hidden-text-on-hover-css)