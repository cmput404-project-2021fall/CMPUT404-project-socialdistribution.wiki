# Fully Functional UIs

## Login
- Login page for signed up user to login from.
- If user tries to access page that is only for logged in users, they will be redirected to login page.
- If login is incorrect, or if there is server error, the error message will popup below the header.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/loginPage.png)

## Signup
- Filling in information correctly and submitting it will prompt a success message on top; User will then wait for admin approval.
- Missing information will be detected from frontend and will throw error message.
- Incorrect formatting of password will be detected from backend and will throw general error message.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/signupPage.png)

## Home Page (Stream)
- Home page will have multiple functions implemented.
- First, it shows list of all the posts that are uploaded on the server; Visibility restrictions are not yet implemented.
- Each post shows number of likes and comments.
- If the post is written by user that is currently logged in, they can access the collapsed arrow that shows option to edit or delete the post.
- If user is logged in, they have access to "Make Post" button as well as "Logout" button instead of "Login" button.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/homePageNew.png)

- Opening up comment section shows list of comments (if there is any) and a form to submit comments with; Commenting not functional atm.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/commentTab.png)

- If post's content type is selected to me CommonMark, it will be rendered as CommonMark.
- (Example post had extra /n in the content, but it is rendered correctly.)

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/commonMarkPost.png)

## Profile/ Edit Profile
- Logged in user can look at their own profile and edit it.
- Currently, users can edit their displayname and github url; profile image editing not functional atm.
- Later, profile url will include author id so that other authors' profiles are visible and different buttons will become available according to current user's relationship with the profile's author.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/profilePage.png)
![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/editProfilePage.png)

## Post Form Page
- Page that shows up after logged in user presses "Make Post" button from home page.
- User can select their post's visibility and content type; fully functional in terms of posting the specified types in database.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/postFormPage.png)

- If user wants to send private post to a friend, selecting Private visibility will display 2nd selection option which lists the user's friends.
- Choosing a friend will set them as the private post's receiver.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/privatePost.png)

## Github Activity
- Pull in my github activity to my “stream”

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/githubActivity.png)

# UIs Only

## Notifications
- Design may get updated.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/notificationPage.png)

## Follower List
- Design may get updated. 
- This page shows followers and will have different button options depending on we follow them back or not.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/followerPage.png)

## Search Post
- Design may get updated
- Search posts by title and display all matches on the homepage.

![alt text](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/blob/dev/doc/searchPost.png)