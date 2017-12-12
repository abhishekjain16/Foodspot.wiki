1.A user related to another user:

a) Admin can view managers:
Login (username: admin password: admin) -> Managers

b)  Admin can edit/approve Managers:
Login (username: admin password: admin) -> Managers -> Click on desired Manager name -> Edit details or check/uncheck Active? to approve manager -> Click on Update Profile.

c) Admin can view drivers:
Login (username: admin password: admin) -> Managers -> Click on desired Manager name -> View Drivers for a particular Restaurant

d) Admin can update/activate/deactivate drivers:
Login (username: admin password: admin) -> Managers -> Click on desired Manager name -> View Drivers -> Click on desired driver's Name -> Update details (and/or) click/unclick on Activate? button -> Click on Update Profile

e) Admin can view chefs:
Login (username: admin password: admin) -> Managers -> Click on desired Manager name -> View Chefs

f) Admin can update/activate/deactivate chefs:
Login (username: admin password: admin) -> Managers -> Click on desired Manager name -> View Chefs -> Click on desired chef's Name -> Update details (and/or) click/unclick on Activate? button -> Click on Update Profile

g) Admin can view all customers:
Login (username: admin password: admin) -> Customers

h) Admin can edit customer details/Activate/Deactivate Customer:
Login (username: admin password: admin) -> Customers -> Click on Edit cog for desired customer -> update desired field or Click on Activate/Deactivate Button -> Click on Update profile

i) Manager can view Chefs:
Login(username: alice password: alice) -> View Chefs

j) Manager can view Drivers
Login(username: alice password: alice) -> View Drivers

k) Manager can activate/deactivate drivers:
Login (username: alice password: alice) -> View Drivers -> Click on Deactivate/Activate button for desired driver

l) Manager can activate/deactivate chefs:
Login (username: alice password: alice) -> View Chefs -> Click on Deactivate/Activate button for desired chef

m) Manager can assign order to Chef:
Login (username: alice password: alice) -> View Orders -> Accepted -> Click on View Order for desired Order -> Click on "Choose Chef" Dropdown list and select desired Chef and Click "Done" 

n) Manager can assign order to Driver:
Login (username: alice password: alice) -> View Orders -> Ready -> Click on View Order for desired Order -> Click on "Choose Driver" Dropdown list and select desired Chef and Click "Done"

o) Driver delivers order marked ready by Chef:
Customer places order(6a) -> Manager Accepts order(1p) -> Manager assigns order to chef(1m)-> Chef views order and Marks Order as ready(6k) -> Manager assigns order to Driver(1n)-> Driver views order and Marks as Delivered(6l)

p) Manager Approves/Cancels order placed by Customer:
Login (username: alice password: alice) -> View Orders -> Paid -> Click on View Order for the desired Order -> Click on Accept Order/Cancel 

q) Admin can view Orders placed by Customers:
Login (username: admin password: admin) -> Orders


2.A user searches for list of restaurants that match criteria
Anonymous users/logged in users can search for restaurants at a desired location:
Open https://food-spot.herokuapp.com/ -> enter desired restaurant name/Cuisine and/or Location -> Click Search

3.A user views details of a restaurants listed in the search results.
Anonymous users/logged in users can search for restaurants in the desired location and view details of any particular restaurant:
Open https://food-spot.herokuapp.com/ -> enter desired restaurant name/Cuisine and/or Location -> Click Search -> Click on Restaurant Name of any desired restaurant from the list 

4.A user views all domain objects related to the user.

a) Anonymous users can search and view listings and details of various restaurants as per location(if required).
Steps as in 2 and 3

b) Customer can view all orders placed by him/her:
Login (username: dan password: dan) -> Click on Account -> Select "My Orders"

c) Manager can view all orders placed at his/her restaurant:
Login(username: alice password: alice) -> View Orders

d) Manager can view Menu & Menu-items  of his/her restaurant:
Login(username: alice password: alice) -> View Menu

e) Chef can view all orders assigned to him/her:
Login(username: bob password: bob) -> View Order

f) Drive can view all orders assigned to him/her:
Login(username: charlie password: charlie) -> View Order

g) Customer can view menu:
Login(username: dan password: dan) -> search for desired restaurant(and/or location)-> Click on Restaurant Name -> Click on Place an Order

h) Manager claims restaurant
Follow steps 2 & 3 -> Click on Claim this restaurant -> Fill Details -> Click Register

i) Chefs register for a Restaurant 
Follow steps 2 & 3 -> Click on Register as a Chef -> Fill Details -> Click Register

j) Drivers register for a Restaurant 
Follow steps 2 & 3 -> Click on Register as a Delivery Agent -> Fill Details -> Click Register

5.A user views all other users related to the user

a) An Admin can view all Users 
As mentioned in 1a, 1c, 1e and 1g steps above

b) A Manager can view Drivers and Chefs of his Restaurant
As mentioned in 1i, 1j steps above


6.A user related to a domain object - Order

a) A Customer can place an order:
Follow steps mentioned in 4g -> Click on Add for desired menu-item/s to be ordered -> Click on Checkout -> Fill Address details and Click Complete

b) A Customer can view orders placed by him/her: Step 4b

c) A Manager can claim a restaurant: Step 4h

d) A Manager views orders
Login (username: alice password: alice) -> View Orders 

e) A Manager Accepts/Cancels Orders: Step 1p

f) Manager Assigns Orders to Chef/Driver: Step 1m/1n

g) Manager can view Menu/Menu Items: 
Login (username: alice password: alice) -> View Menu

h) Manager can add Menu/Menu Items:
Menu: Login (username: alice password: alice) -> View Menu -> Fill required fields -> Click on Done
Menu-item: Click on View Menu -> Click on Edit -> Click on Add Menu Item -> Fill Details -> Click on Add menu item

i) Manager can delete Menu/Menu items:
Menu: Login (username: alice password: alice) -> View Menu -> Click on Edit -> Click on Delete Menu
Menu-item: Click on View Menu -> Click on Edit cog in front of menu item -> Click on Delete Menu item

j) Manager can update Menu/Menu items:
Menu: Login (username: alice password: alice) -> View Menu -> Click on Edit -> update required fields -> Click on Done
Menu-item: Click on View Menu -> Click on Edit cog in front of menu item -> update required fields -> Click on Update Menu item

k) A Chef can view and mark an order as ready:
Follow step 4e -> Click on Mark as Ready

l) A Driver can view and mark an order as delivered
Follow step 4f -> Click on Mark as Delivered

7) A domain object related to another domain object
An order contains several Order-items: Follow Step 6a

8) An admin can update a user:

a) Admin can activate a manager: Step 1b

b) Admin can activate a Chef: Step 1f

c) Admin can activate a Driver: Step 1d

d) Admin can activate a Customer: Step 1h

9) An admin lists all users: Follow Step 1(a,c,e,i,j)

10) An admin edits/updates a particular user:

a) An Admin can edit/update details of a Manager: Step 1b

b) An Admin can edit/update details of a Driver: Step 1d

c) An Admin can edit/update details of a Chef: Step 1f

d) An Admin can edit/update details of a Customer: Step 1h

11) An admin removes a user:

a) Admin can deactivate a manager: 1b

b) Admin can deactivate a Chef: Step 1f

c) Admin can deactivate a Driver: Step 1d

d) Admin can deactivate a Customer: Step 1h




