# User Stories

## User Story ID: #1

I am a Seller and I want to check my listings the moment I login because, I value a concise and intuitive vending experience on a website.

### Breakdown 1:

We would setup a portal for the seller, once they login, the account will pull their current listings from the database and display them.

### Acceptance Testing 1:

- User enters the login portal and enters a username and password
- The user will then be redirect to the seller portal
- Users listings will be displayed on the mainpage of the seller portal
- Finished

## User Story ID: #2

I am a Seller and I want to have a more secure login process because, I highly value security.

### Breakdown 2:

Setup an email database which stores the emails of sellers, then, when a user with a seller tag logs in, it will send a verification email to them. Once the email code is verified, the user is then returned to their seller portal.

### Acceptance Testing 2:

## User Story ID: #3

I am a Seller and I want to check my messages the moment I login because, communication with a client is important to me.

### Breakdown 3:

We would setup a portal for the seller, once they login, the account will pull their message history and any new messages from the database and display them.

### Acceptance Testing 3:

## User Story ID: #4

As a buyer, I want to be able to create an account and then view any listings near my location, to see if I can meet up with the seller.

### Breakdown 4:
To accomplish this goal, we would set up a database that will store the user's information. Thus use the user's location provided and display other listings near the seller. Buyers will be able to then message the seller of his or her listing and discuss a place to meet up and make the transaction.

### Acceptance Testing 4:

## User Story ID: #5

As a buyer, I want to be able to view the items I have on a watchlist, as I might want to make a decision later.

### Breakdown 5:
To accomplish this goal, we have a database that would store any listing the user would like to add to their watchlist. This watchlist will only be shown to the user who has added it to their watchlist. The user could then refer back to the listing and decide whether or not they would like to inquire the seller about the item of interest.

### Acceptance Testing 5:

- User logs in with a buyer account and is redirected to the buyer portal
- User must add items to their wishlist
- User will then click on the wishlist button
- Items will be displayed in the wishlist portal
- Finished

## User Story ID: #6

As a buyer, I want to be able to directly message the seller about an item, just to see if it's something I'd be sure I'd want to buy.

### Breakdown 6:
To accomplish this goal, we would set up a database for users to create and send messages to each other. This contact would only be done if the seller has listed something that they want to sell and the buyer selects the option to contact the seller. They could then exchange information to create a meet-up and make their transaction.

### Acceptance Testing 6:

## User Story ID: #7

As a buyer, I want to be able to filter certain items I am looking for, this would help me find more specific listings faster.

### Breakdown 7:
To accomplish this goal, we would set up a database for users to use keywords to filter their specific searches. The keywords would fall under categories that could show the item or similar items that people have listed on their page.

### Acceptance Testing 7:

- User clicks login button
- Enter username and password
- Click the search bar and enter a name of an item
- The page will then display all items with the same name
- Finished

## User Story ID: #8

As a guest, I want to be able to browse any item listings without making an account.

### Breakdown 8:
In order to complete this task, we must display item listings to the user without prompting the user for a login or registration. The website will have to have a default guest portal that has limited access to functions that users with an account would otherwise be able to use.

### Acceptance Testing 8:

- Guest enters the mainpage
- Mainpage will then display the listings from all sellers
- Finished

## User Story ID: #9

As a guest, I want to be able to use the search feature to search for specific items with available listings.

### Breakdown 9:
In order to complete this task, we must develop a search bar that takes input and compares it to item listings saved in the database. If the input string matches the name of an item listing the database will return the listing along with details specific to the listing. 

### Acceptance Testing 9:

- Guest does not login
- Click the search bar
- Enter a name of an item
- Webpage displays item listings with the keyword in the title
- Finished

## User Story ID: #10

As a guest, I want to be able to have the option to create an account so that I can become a buyer or seller.

### Breakdown 10:
In order to complete this task, we must create a button with a link to an input box that allows the guest user to register an account with the choice of making a buyer or seller account. The buyer and seller account will have different permissions.

### Acceptance Testing 10:

- Guest will click the register button
- Guest will enter the necessary information to create an account
- Webpage will redirect the guest based on the account type created
- Finished

## User Story ID: #11

As an admin, I want to be able to see what sellers have sold to which buyers.

### Breakdown 11:

In order to complete this task we must develop an admin portal, that allows the admin to access specific functions. From the portal, the admin will be able to use a function to see recently sold items. This function will allow the admin to see items that have been registered as recently sold in the website database.

### Acceptance Testing 11:

## User Story ID: #12

As an admin, I want to be able to check the traffic on the site, and how many users are active at any given time.

### Breakdown 12:

In order to complete this task we must develop an admin portal, that allows the admin to access specific functions. From the portal, the admin will be able to use a function to monitor website traffic. This function will allow the admin to see activity on the website from the website server.

### Acceptance Testing 12:

## User Story ID: #13

As an admin, I want to be able to check user reports and take proper action.

### Breakdown 13:

In order to complete this task we must develop an admin portal, that allows the admin to access specific functions. From the portal, the admin will be able to access a list of recent reports. The admin can then either dismiss a report, or accept it. Accepting a report will give the admin the option to delete the listing or delete the account.

### Acceptance Testing 13

