# Use Cases
## Inventory
### UC01.01
**Use Case Name**  
AddOwnerItem  
**Participating Actors**  
Owner  
**Goal**  
Add an item to inventory  
**Trigger**  
Owner hits the Add option in inventory menu  
**Precondition**  
Owner knows the name, quality, quantity, category , is tradable and comments, (optional photo)  
**Postcondition**  
On success item will be added to the inventory  
**Exception**  
Invalid input, unable to connect to server (prompt offline use case)  
**Related User Stories**  
US01.01.01, US01.03.01, US01.06.01, US01.07.01, US03.02.01, US06.01.01, US06.02.01, US06.03.01, US09.01.01  
**Basic Flow**  
1.0: System checks if the App is online  
2.1.0: Runs the draft version of add item if the app is offline  
2.1.1: System opens up a create item page to receive all initial Owner inputs relevant to the item (such as   assigning categories or writing comments) with the option to save item as draft.
2.1.2: Owner saves data, and item entry is stored as a draft item.  
2.1.3: When app gets connectivity, Owner can add draft to inventory  
2.2.0: Runs regular version of add item if the app is not offline.  
2.2.1: System opens up a create item page to receive all initial Owner inputs relevant to the item (such as assigning categories or writing comments) with the option to add item to inventory.  
2.2.2: Owner submits item to be sent to inventory.  
3.0: Item data is reviewed by System to decided item permissions after inventory placement.  
//not sure how we plan to do inventory and item interaction yet so not sure how items should be stored  
4.0: System assigns permissions and tags to item based on Category data and public/private setting and item is added to inventory.  

### UC01.02
**Use Case Name**  
RemoveOwnerItem  
**Participating Actors**  
Owner  
**Goal**  
Remove an item from inventory  
**Trigger**  
Owner hits Remove option in inventory menu  
**Precondition**  
Owner know the name of the item they want to remove  
**Postcondition**
On success the item will be removed from inventory  
**Exception**  
No item in the list, unable to connect to server (prompt offline use case)  
**Related User Stories**  
US01.01.01, US01.05.01  
**Basic Flow**  
1.0: Owner selects item in inventory to delete.  
2.0: System removes item from inventory  

### UC01.03
**Use Case Name**  
EditOwnerItem  
**Participating Actors**  
Owner  
**Goal**  
Edit attribute of item  
**Trigger**  
Owner hits the Edit option in inventory menu  
**Precondition**
Owner knows name of item they want to edit  
**Postcondition**  
On success item information is changed to new  
**Exception**  
Invalid parameter, unable to connect to server (prompt offline use case)  
**Related User Stories**  
US01.01.01, US01.03.01, US01.04.01, US03.02.01, US06.01.01, US06.02.01, US06.03.01, US06.03.01, US09.01.01  
**Basic Flow**  
1.0 Owner selects the Edit option  
1.1 Owner selects the item to edit  
1.2 Owner edits any information about the item such as quantity, quality, name etc.  
2.0 System saves the edited item  

### UC01.04
**Use Case Name**  
ViewOwnerInventory  
**Participating Actors**  
Owner  
**Goal**  
See list of owner items  
**Trigger**  
Select inventory view option  
**Precondition**  
Owner wants to look at inventory  
**Postcondition**  
A list of owner item is displayed  
**Exception**  
  
**Related User Stories**  
US01.02.01, US01.03.01, US06.02.01  
**Basic Flow**  
1.0: System finds all items in owners inventory  
2.0: System displays the names of all items found in inventory   
//do we want to do images as thumbnails beside picture as well as something viewable?  

### UC01.05
**Use Case Name**  
ViewOneInventoryItem  
**Participating Actors**  
Owner  
**Goal**  
View item details  
**Trigger**  
Owner selects the item  
**Precondition**  
Owner wants to know item details  
**Postcondition**  
On success item details are shown  
**Exception**  
  
**Related User Stories**  
US01.03.01, US06.02.01  
**Basic Flow**  
1.0  Owner selects the item  
2.0 System takes owner to a new page containing item details  
## Friends
### UC02.01
**Use Case Name**  
FindUserProfile  
**Participating Actors**  
Owner  
**Goal**  
Find user profile by entering their username  
**Trigger**  
Owner choose “Find Friend” option  
**Precondition**  
Owner knows friend’s username  
**Postcondition**  
Owner sees friend’s profile page  
**Exception**  
No User under that name found  
**Related User Stories**  
US02.01.01, US02.05.01  
**Basic Flow**  
1.0 Owner selects “Friends” option  
2.0 System displays all friends in owner’s friend list  
3.0 Owner selects the friend  
4.0 System takes the owner to friend’s profile  

### UC02.02
**Use Case Name**  
AddFriend  
**Participating Actors**  
Owner, Friend  
**Goal**  
Add a friend  
**Trigger**  
Owner presses “Friend Request” option on friend’s profile page  
**Precondition**  
Friend exists and on Friend’s profile page  
**Postcondition**  
On success friend is added as a friend  
**Exception**  
Friend not exist, Friend reject “Friend Request”  
**Related User Stories**  
US02.02.01  
**Basic Flow**  
1.0 Owner selects “Find Friend” option  
2.0 System takes owner to another page and ask them enter friend’s username  
3.0 Owner enters the username  
4.0 System displays friend’s profile if the friend exists  
5.0 Owner selects “Add Friend” option from friend’s profile  

### UC02.03
**Use Case Name**  
RemoveFriend  
**Participating Actors**  
Owner  
**Goal**  
Remove friend from friend list  
**Trigger**  
User clicks “Delete Friend” option from friends profile  
**Precondition**  
Owner is friends with the friend  
**Postcondition**  
On success friend is removed from friend list  
**Exception**  
Owner is not friends with the other user   you for the last halogaf thread closer

but that had me cracking up LOL
**Related User Stories**  
US02.03.01  
**Basic Flow**  
1.0 Owner selects “Find Friend” option or selects the friend from their friend list.  
2.0 If owner selects “Find Friend” option then system asks them to enter the username of the friend  
2.1 System takes them to friend’s profile  
4.0 Owner selects “Remove Friend” option  

### UC02.04
**Use Case Name**  
CreateOwnerProfile  
**Participating Actors**  
Owner  
**Goal**  
Create a profile page for owner  
**Trigger**  
Owner signed up for an account with BEST APP EVAR  
**Precondition**  
Owner must sign up for BEST APP EVAR  
**Postcondition**  
Owner profile is created on success  
**Exception**  
Invalid input for profile information  
**Related User Stories**  
US02.04.01, US09.02.01  
**Basic Flow**  
1.0 Owner signed up for an account  
1.1 Owner selects “Create Profile” option  
2.0 System displays the profile page to be created  
3.0 Owner creates profile  
4.0 System saves and updates the profile  

### UC02.05
**Use Case Name**  
EditOwnerProfile  
**Participating Actors**  
Owner  
**Goal**  
Edit owner profile  
**Trigger**  
Hit “Edit Profile” option on profile page  
**Precondition**  
User must have a profile  
**Postcondition**  
User updated profile   
**Exception**  
Invalid input  
**Related User Stories**  
US02.04.01, US10.02.01  
**Basic Flow**  
1.0 Owner selects “Edit Profile” option  
2.0 System displays owner profile  
3.0 Owner edits their profile   
4.0 System saves and shows an updated profile  

## Browse/Search Inventory Friend
### UC03.01
**Use Case Name**  
BrowseFriendInventoryText  
**Participating Actors**  
Owner  
**Goal**  
Search items in friend’s inventory  
**Trigger**  
Hit the “Search by Name” option in Browse Friend Inventory  
**Precondition**  
Person is a friend and vaguely know the name  
**Postcondition**  
Owner finds the item they were looking for, or items that are similar in search name, or no items at all  
**Exception**  
  
**Related User Stories**  
US03.01.01, US03.01.03, US03.02.01, US06.02.01  
**Basic Flow**  
1.0 Owner selects “Find Friend” option  
1.1 Owner enters friend name  
2.0 System takes owner to friend’s profile  
3.0 Owner selects “Inventory” option  
4.0 System displays friend inventory  

### UC03.02
**Use Case Name**  
BrowseFriendInventoryCategory  
**Participating Actors**  
Owner  
**Goal**  
Search friend’s inventory by category  
**Trigger**  
Owner hits “Search Inventory by Category” option  
**Precondition**  
Owner knows the category he is searching for  
**Postcondition**  
Inventory according to the category in displayed  
**Exception**  
  
**Related User Stories**  
US03.01.02, US03.02.01, US06.02.01  
**Basic Flow**  
1.0: System brings up category selection  
2.0: Owner selects a category  
3.0: System brings up all items in friends inventory under category  
4.0: System displays all items under category specified to owner from friend’s inventory  

## Trade With Friends
### UC04.01
**Use Case Name**  
OfferTradeFriend  
**Participating Actors**  
Borrower and owner  
**Goal**  
Submit an offer for a  <THING> the friend owns  
**Trigger**  
Choose item and hit “Submit Offer” option  
**Precondition**  
Select item to make offer and possess/select 0 or more items  
**Postcondition**  
Offer submitted to the owner  
**Exception**  
Cancel Trade, No connectivity (prompt offline use case)  
**Related User Stories**  
US04.01.01, US04.05.01, US04.06.01, US06.02.01, US09.02.01  
**Basic Flow**  
1.0: System pulls up Borrower inventory  
2.0: Borrower selects an item from personal inventory for trade, with the option to offer no items  
2.1: If app is not online, Borrower trade offer is saved.  
2.2: System sends offer once app is online  
2.3: Borrower can cancel trade offer  
3.0: Borrower submits trade offer  
4.0: System sends offer  

### UC04.02
**Use Case Name**  
NotifyTradeOffer  
**Participating Actors**  
Borrower and Owner  
**Goal**  
See item trade offer  
**Trigger**  
Offer has been made for the owner’s item  
**Precondition**  
Friend made offer to owner  
**Postcondition**  
Owner is notified of Offer  
**Exception**  
  
**Related User Stories**  
US04.02.01  
**Basic Flow**  
1.0: System detects new offer from Borrower  
2.0: System displays a message to Owner about new offer  

### UC04.03
**Use Case Name**  
OwnerTradeVerdict  
**Participating Actors**  
Owner  
**Goal**  
To decide to either accept/decline trade offer  
**Trigger**  
Offer has been made to Owner’s item  
**Precondition**  
Trade is offered for Owner’s item  
**Postcondition**  
Trade is accepted or declined  
**Exception**  
  
**Related User Stories**  
US04.03.01, US06.02.01  
**Basic Flow**  
1.0 System notifies owner about the offer  
2.0 User clicks on the notification.  
3.0 System takes owner to the offer page  
4.0 Owner accepts or decline the offer  

### UC04.04
**Use Case Name**  
OwnerCounterOffer  
**Participating Actors**  
Borrower, Owner  
**Goal**  
Make new offer for Owner’s item  
**Trigger**  
Owner declined previous offer made by borrower  
**Precondition**  
Owner declined previous offer made by borrower  
**Postcondition**  
Submit new counter offer,cancel trade , no connectivity (prompt offline use case)  
**Exception**  
  
**Related User Stories**  
US04.04.01, US04.05.01, US04.06.01, US06.02.01, US09.02.01  
**Basic Flow**  
1.0: 

### UC04.05
**Use Case Name**  
OfferAuthenticated   
**Participating Actors**  
Owner and Borrower  
**Goal**  
Notify all parties that trade has been accepted on both ends. Add comments on how to communicate with each other  
**Trigger**  
Trade is accepted by both parties   
**Precondition**  
Trade is accepted by both parties  
**Postcondition**  
Both parties received an email telling them the trade was successful as well as contact information from each person’s profile (phone number / emails / etc) to continue the trade in real life  
**Exception**  
  
**Related User Stories**  
US04.07.01  
**Basic Flow**  
1.0: System obtains profile information on Borrower and Owner  
2.0: System sends trade success message and contact information to Owner and Borrower  

### UC04.06
**Use Case Name**  
BrowseTradesAsOwner  
**Participating Actors**  
Profile User  
**Goal**  
Browse all the past and current trades involving the owner  
**Trigger**  
Owner hits “Browse Trades as Owner” option  
**Precondition**  
Owner hit “Browse Trade” option  
**Postcondition**  
Trades by category are displayed  
**Exception**  
  
**Related User Stories**  
US04.08.01, US04.09.01  
**Basic Flow**  
1.0: System checks if Owner wants to see current trades or past trades  

### UC04.07
**Use Case Name**  
BrowseTradesAsBorrower  
**Participating Actors**  
Borrower  
**Goal**  
Browse trades as a borrower  
**Trigger**  
Owner hits “Browse trade as Borrower” option  
**Precondition**  
Owner hits “Browse trade as Borrower” option  
**Postcondition**  
Trades by category are displayed  
**Exception**  
  
**Related User Stories**  
US04.08.01, US04.09.01  
**Basic Flow**  
1.0 Owner selects browse trade  
2.0 System takes owner to trades made screen  
3.0 Owner selects “Browse Trade As Borrower” option  
4.0 System displays all the trades as borrower  

### UC04.08
**Use Case Name**  
BrowseAllTrades  
**Participating Actors**  
Owner  
**Goal**  
To be able to browse all the trades made by the owner  
**Trigger**  
Owner hits “Browse all trades” option  
**Precondition**  
Owner hits “Browse all trades” option  
**Postcondition**  
All trade initiated by Owner and trade offered to Owner displayed  
**Exception**  
  
**Related User Stories**  
US04.08.01, US04.09.01  
**Basic Flow**  
1.0 Owner selects browse trade  
2.0 System takes owner to trades made screen  

## Photographs Of Items
### UC05.01
**Use Case Name**  
EnlargePhotograph  
**Participating Actors**  
Owner  
**Goal**  
To be able to see the  enlarged photograph  
**Trigger**  
Owner taps on the photo  
**Precondition**  
Owner selects a photo in either the item profile  
**Postcondition**  
Enlarged photo is shown  
**Exception**  
No internet connection  
**Related User Stories**  
US06.02.01  
**Basic Flow**  
1.0 Owner clicks on the photograph  
2.0 System displays the enlarged photograph   

### UC05.02
**Use Case Name**  
ImageSizeTooBig  
**Participating Actors**  
SysAdmin  
**Goal**  
To prevent images of 65536 bytes or more being used  
**Trigger**  
When image is selected that is 65536 bytes or more to be used  
**Precondition**  
Owner chose a photo that is over 65536byte to be used  
**Postcondition**  
Owner is prompt to choose another image and oversized image is not uploaded to server  
**Exception**  
Image is still too large, no image selected  
**Related User Stories**  
US06.04.01  
**Basic Flow**  
1.0 Owner selects “Edit Profile” option  
2.0 System displays owner profile  
3.0 Owner selects add image option  
4.0 System asks the owner if they want to “Take photo” or “Choose Photo”.  
5.0 Owner selects takes a photo or chooses a photo  
6.0 System notifies the user of the big image size  

### UC05.03
**Use Case Name**  
PhotoInventoryDownload  
**Participating Actors**  
Borrower  
**Goal**  
To be able to check if the photo is downloadable and download it  
**Trigger**  
When user selects “Download image” option in item profile  
**Precondition**  
Borrower selected an item in inventory, and selects the “Download image” option  
**Postcondition**  
Borrower download selected item image onto device  
**Exception**  
No internet connection, no memory, do not want to download  
**Related User Stories**  
US06.05.01, US10.01.01  
**Basic Flow**  
1.0 Owner selects the photo  
2.0 System enlarges the photo  
3.0 Owner presses the screen for a few seconds  
4.0 System displays “Download Image” option if the image is downloadable  
5.0 Owner selects “Download image” option  
6.0 System downloads the photograph   

## Offline Behaviour
### UC07.01
**Use Case Name**  
MakeInventoryOffline  
**Participating Actor**  
Owner  
**Goal**  
To be able to make changes to the inventory while offline  
**Trigger**  
Owner made item when no connectivity  
**Precondition**  
No connectivity and user made trade item  
**Postcondition**  
New inventory is waiting to be pushed  
**Exception**  
  
**Related User Stories**  
  
**Basic Flow**  
1.0 Owner tries to add, edit or remove item from inventory when offline by clicking on one of the options  
2.0 System takes the owner to selected option page  
3.0 Owner makes changes to inventory  
4.0 System saves changes to the inventory  

### UC07.02
**Use Case Name**  
MakeTradeOffline  
**Participating Actor**  
Owner  
**Goal**  
To be able to make a trade offline  
**Trigger**  
Owner made trade when no connectivity  
**Precondition**  
No connectivity and user made trade offer  
**Exception**  
  
**Related User Stories**  
  
**Basic Flow**  
1.0 Owner opens inventory and selects the item they want to trade  
2.0 System shows “Trade item with friend” option  
3.0 Owner selects the option  
4.0 System takes Owner to friend list page  
5.0 Owner offers a trade  

### UC07.03
**Use Case Name**  
OfflineBrowseFriendCache  
**Participating Actor**  
Owner  
**Goal**  
To be able to view most recent friend inventory  
**Trigger**  
No connectivity, Owner view Friend inventory  
**Precondition**  
Owner previous visited Friend’s inventory, no connectivity  
**Exception**  
Friend was not recently viewed  
**Related User Stories**  
US09.03.01  

### UC07.04
**Use Case Name**  
BooleanDownloadImagePreference  
**Participating Actor**  
Owner  
**Goal**  
To be able to specify if the user wants to download the image or not  
**Trigger**  
Choose to download an image  
**Precondition**  
Owner decides to download an image  
**Postcondition**  
Image is either downloaded or not downloaded   
**Exception**  
No memory available on device, no connectivity  
**Related User Stories**  
US10.01.01  
**Basic Flow**  
1.0 User goes to settings > photo settings  
2.0 System displays photo settings  
3.0 Owner selects if they want to be able to download images or not  

## Configuration
### UC08.01
**Use Case Name**  
CreateAccount  
**Participating Actor**  
User  
**Goal**  
To be able to create an account on “BEST APP EVAR”  
**Trigger**  
User selects “Create Account” option  
**Precondition**  
User has downloaded the app  
**Postcondition**  
On success an account is created for the owner  
**Exception**  
Invalid Information provided, no internet connection  
**Related User Stories**  
  
**Basic Flow**  
1.0 User opens the app and selects “Create Account” option  
2.0 System asks the user to enter a username and password  
3.0 Users enters the informations and hits “done” option  
4.0 System creates an account for the user  
Exceptions  
3.1 Owner enters invalid username and password  
4.1 No internet connection 


## Item GeoLocation
### UC11.01
**Use Case Name**  
DefaultGeoLocation  
**Participating Actor**  
User  
**Goal**  
To be able to set a default Lat/Long geolocation for items   
**Trigger**  
User Saves item after creating  
**Precondition**  
Item is being created    
**Postcondition**  
On success a default geolocation is given to the item  
**Exceptions**  
None  
**Related User Stories**  
US1.01.01, US1.03.01, US03.02.01. US11.02.01, US11.04.01
  
**Basic Flow**  
1.0: System checks if the App is online  
2.1.0: Runs the draft version of add item if the app is offline  
2.1.1: System opens up a create item page to receive all initial Owner inputs relevant to the item (such as assigning categories or writing comments) with the option to save item as draft.  
2.1.2: Owner saves data, and item entry is stored as a draft item.  
2.1.3: When app gets connectivity, Owner can add draft to inventory  
2.1.4: System assigns a default geolocation for item when app gets connectivity and saves  
2.2.0: Runs regular version of add item if the app is not offline.  
2.2.1: System opens up a create item page to receive all initial Owner inputs relevant to the item (such as 
assigning categories or writing comments) with the option to add item to inventory.  
2.2.2: Owner submits item to be sent to inventory.  
2.2.3: System assigns a default geolocation for item on save.  
3.0: Item data is reviewed by System to decided item permissions after inventory placement.  
4.0: System assigns permissions and tags to item based on Category data and public/private setting and item is added 
to inventory.    

Exceptions  
None 

### UC11.02
**Use Case Name**  
SearchItemLocation  
**Participating Actor**  
User  
**Goal**  
To be able to search for items near users current location  
**Trigger**  
User Searches for Item  
**Precondition**  
Item is public and has a geolcation  
**Postcondition**  
On success item can be seen at a certain distance away  
**Exceptions**  
User is offline, User searches for invalid name  
**Related User Stories**  
US03.01.01, US03.01.02, US03.02.01, US09.03.01  

**Basic Flow**  
1.0 Owner selects the "Search for Items Near Me" Button  
2.0 Owner can Search for specific Item  
3.0 Nearest item searched will popup for them  

### UC11.03  
**Use Case Name**  
UserLocationGPS  
**Participating Actor**  
User  
**Goal**  
Be able to determine user's geolocation using GPS  
**Trigger**  
User Searches for their Geolocation  
**Precondition**  
User has an account  
**Postcondition**  
On success user's geolocation can be seen from GPS  
**Exceptions**  
User is offline, GPS is offline, GPS is in powersaving mode  
**Related User Stories**  
US02.04.01, US02.05.01  

**Basic Flow**  
1.0 Owner goes to their own profile
2.0 User clicks get geolocation button
3.0 Using GPS, User's location is set

### UC11.04
**Use Case Name**  
EditItemGeolocation
**Participating Actor**  
User  
**Goal**  
Be able to change geolocation of any item  
**Trigger**  
User edits their items current geolocation  
**Precondition**  
User has an inventory, User has atleast one Item in that inventory  
**Postcondition**  
On success edited item will now have a new geolocation  
**Exceptions**  
User is offline, GPS is offline, GPS is in powersaving mode  
**Related User Stories**  
US01.01.01, US11.01.01  (need more here)  

**Basic Flow**  
1.0 Owner goes to their inventory  
2.0 User clicks on item they want to edit  
3.0 Edit item menu opens, allows user to change and set new geolocation  

## Top Traders  
### UC12.01  
**Use Case Name**  
TopTrader  
**Participating Actor**  
User  
**Goal**  
To be able to see friends and users who are top-traders  
**Trigger**  
User selects someones profile who is a "Top Trader"  
**Precondition**  
User has an account  
User has friends  
**Postcondition**  
On success an account is given the title of top trader based off of most successful trades    
**Exception**  
No friends  
**Related User Stories**  
US04.01.01, US04.03.01, US04.07.01, US04.09.01  
  
**Basic Flow**  
1.0 User opens "Traders"  
2.0 User opens "Search Friends"  
3.0 After searching for friend who is a top trader, it will be shown on their account that they are a top trader  
Exceptions  
2.1 User has no friends  

## Item Cloning  
### UC13.01   
**Use Case Name**  
ItemClone  
**Participating Actor**  
User  
**Goal**  
To be able to clone another user's item, if the User owns the item  
**Trigger**  
User selects a game that they own from someones profile  
**Precondition**  
User has an account  
User has friends  
User has a game in their inventory
**Postcondition**  
On success the user is able to successfully clone an item that they own      
**Exception**  
No items  
No friends  
**Related User Stories**  
US01.02.01, US01.03.01, US03.01.01, US03.01.02, US03.01.03, US03.02.01, US09.03.01  
  
**Basic Flow**  
1.0 User opens "Traders"  
2.0 User opens "Search Friends"  
3.0 After searching for friend who has a game that they own, User clicks "Clone Game" button  
Exceptions  
2.1 User has no friends  
3.1 User has no games in their inventory  