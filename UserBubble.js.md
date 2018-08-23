## Description
Is displayed in the header (top-right) when user is logged in and inside the App. Displays the picture, name and status of the user and handles navigation links for the user profile related pages

## Imports
* Link
* WithRouter

## Queries
```
query UserBubbleQuery($id: ID!) {
  users where ID = $id{
    name
    picture
    status
  }
}
```