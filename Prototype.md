User to User Relations:
1. Customer - Manager: Customer orders from a restaurant which belongs to a manager.Manager approves or cancels an order done by a customer.
2. Customer - Admin: Admin can modify customer's profile. Admin can activate/deactivate any customer. Admin can check customer's previous orders.
3. Admin - Manager - Admin approves manager's claim to a restaurant.
4. Admin - Chef - Admin can view all the chefs of a particular restaurant. Admin can deactivate/activate any chef.
5. Admin - Driver - Admin can view all the drivers of a particular restaurant. Admin can deactivate/activate any driver.
6. Manager - Chef - Manager approves a request from the chef for his restaurant. Manager assigns orders to a particular chef.
7. Manager - Driver - Manager approves a request from the driver for his restaurant. Manager assigns orders to a particular driver for delivery.
8. Chef - Driver -  Chef marks order ready, then in turn manager is able to assign an order to the driver.
Testing criteria - Create an order from a restaurant which has manager and menu available. The manager would be able to see the order and take appropriate action of either canceling it or accepting it and assigning to it of its chef. Chef then checks the order on this list. Chef marks the order as ready. The manager then assigns the order again to a particular driver. The driver then delivers the food to the customer and marks the order as delivered.

User to Domain:
1. Anonymous to Restaurants - Any User can access search page and search for a variety of restaurants by entering restaurant name, cuisine, any particular type of food along with the optional feature of adding the location. The user can browse through a list of options available and also go to a particular restaurant to read its reviews.
2. Customer to Order - A logged in user can go to a particular restaurant of their choice and place an order via checkout process. They can view the menu and menu items. The customer can add items from the menu and they should be able to see the live cart on the side. The customer can update/modify the cart on the go and even delete an item from cart. Order gets updated automatically on every change. The customer can also see delivery charges for each restaurant as well as tax (if any) along with minimum order limit. Customer can then check out the items added to cart and enter their delivery address.
After entering the address the Order goes to complete state for Manager's approval.
3. Manager - Order: Manager receives an order from Customer. Manager can either cancel the order or approve it. With approval manager also need to assign the order to a particular chef. After food is ready from chef's end then manager again assigns the order to a Driver for delivery.
4. Manager - Menu - Menu Items: Manager has the ability to add/update or delete menu and menu items at his restaurant.
Manager can add menu items along with price and description for menu. Manager also sets delivery charge along with minimum order limit with this.
5. Chef - order: Chef can check all the orders that are assigned to them. Chef can see all the details in the order necessary to prepare them. Chef then marks the order as ready.
6. Driver - order: Driver can check all the orders that are assigned to them. The driver can see all the details in the order necessary to deliver them along with delivery items. The driver then marks the order as delivered after delivering.
7. Customer - Menu: Customer can see all the items in the menu for a particular restaurant.
8. Manager - Restaurant: Manager claims the restaurant which in turn is approved by admin.
9. Chef - Restaurant: Chef can request for access for the role of chef at particular restaurant. Chef is granted access to a restaurant after manager's approval.
10. Driver - Restaurant: Driver can request for access for the role of driver at a particular restaurant. The driver is granted access to a restaurant after manager's approval.


