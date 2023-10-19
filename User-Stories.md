# User Stories

## Users 

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to landing page.
      * So that I can easily log out to keep my information secure.

## Expenses

### Create Expense

* As a logged in user, I want to be able to create new expense.
  * When I'm on the `/all` page:
    * I can add a new expense by clicking "Add an expense" button to open the modal to create an expense.
      * So that I can keep track of all the spending I have.

### Viewing Expenses

* As a logged in user, I want to be able to view all my expenses.
  * When I'm on the `/all` page:
    * I can view all expenses.
      * So that I can keep track of all the spending I have and interact with my expenses.
  * When I'm on the `/search` page:
    * I can view the expenses with search keyword.
      * So that I can read and interact with the expenses I am looking for.
 
* As a logged in user, I want to be able to view a specific expense and its associated expense information.
  * When I'm on the `/all` page:
    * I can view the detail of the expense.
      * So that I can read and interact with the expense.

### Updating Expense

* As a logged in user, I want to be able to edit my task by clicking edit expense button to open a modal to update the expense details.
  * When I'm on the `/all` pages:
    * I can click "Edit" button to make permanent changes to expense I have posted.
      * So that I can fix any errors or update the name of expense and price I make in my expense.

### Deleting Expense

* As a logged in user, I want to be able to delete my expense by clicking a Delete button associated with the expense anywhere that expense appears.
  * When I'm on the `/all` or `/group/:groupid` pages:
    * I can click "Delete" button to permanently delete a expense I have posted.
      * So that when I realize I don't need to keep track of the expense, I can easily remove it.


## Groups

### Create Groups

* As a logged in user, I want to be able to create new group.
  * When I'm on the `/all` page:
    * I can click on the ADD icon to open a modal to create new group.
      * So that I can categorize expense with group.

### Viewing Groups

* As a logged in user, I want to be able to view all my groups.
  * When I'm on the `/all` or any page:
    * I can view all groups on the left side.
      * So that I can read and interact with my groups.

* As a logged in user, I want to be able to view a specific group and its associated expenses.
  * When I'm on the `/group/:groupid` or any page:
    * I can view the content of the group, as well as the associated expenses.
      * So that I can read and interact with the expenses inside the group.

### Updating Group

* As a logged in user, I want to be able to edit my group by clicking 'Edit' button next to group name in group detail.
  * When I'm on the `/group/:groupid` pages:
    * I can click "Edit" button to make permanent changes to group I have made.
      * So that I can update the name of the group.

### Deleting Group

* As a logged in user, I want to be able to delete my group by clicking a Delete button associated with the group anywhere that group appears.
  * When I'm on the `/group/:groupid` pages:
    * I can click "Delete" to permanently delete a group I have made.
      * So that when I realize I don't need group and the expenses inside, I can easily remove it.

## Friends

### Add Friends

* As a logged in user, I want to be able to add new friend.
  * When I'm on the `/all` page or any page:
    * I can click on the ADD icon to open a modal to add new friend.
      * So that I could add new friends by their email.
      * If the friend you want to add is not registered in the system, you can't add them to your friend list.

### Viewing Friends 

* As a logged in user, I want to be able to view all my friends.
  * When I'm on the `/all` or any page:
    * I can view all friends on the left side.
      * So that I can read and interact with my friends.

### Updating Friend
* As a logged in user, I want to be able to edit my friend by clicking 'Edit' button next to friend name in friend detail.
  * When I'm on the `/frined/:friendid` pages:
    * I can click "Edit" button to make permanent changes to friend I have.
      * So that I can update the name of the friend with a nickname (You can't change name of friends).

### Deleting Friend

* As a logged in user, I want to be able to delete my friend by clicking a Delete button associated with the friend anywhere that friend appears.
  * When I'm on the `/frined/:friendid` pages:
    * I can click "Delete" to permanently delete a friend I have made.
      * I can remove a friend from my friend list without any change to associated expenses or groups.