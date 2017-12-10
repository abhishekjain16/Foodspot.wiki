Welcome to the Foodspot wiki!

Group Members: Abhishek Jain, Sadaab Ali Gulani, Vivek Nair

Project Name: Foodspot

Problem Statement: 
It would be a tiresome task to try out and find the best food joints near you, especially when you are new to a city or traveling. It is also a tough task to set up, manage and grow your restaurant business and reach out to the mass with your food.
Through this project, we attempt to make life easier for the restaurant owners and hungry food seekers. It is an online portal where people can find the best restaurants nearby and order food. It also allows the restaurant owners to host their restaurants online for wider reach and to manage their business in a better way. These are some of the activities which can be performed on the portal:
1. Search for best restaurants in an area you desire.
2. Check different restaurants and its details. Along with images or videos.
3. Order food online.
4. Post your restaurant on the website.
5. The manager can manage(add, delete and update) chefs and their details in your restaurant.
6. The manager can manage(add, delete and update) delivery drivers and their details in your restaurant.
7. Customers can rate and review the restaurant.
8. The chef can manage(add, delete and update) menu items on the menu.
9. Chef can check order items.
10. The driver can view order and update delivery status.
 

Domain Objects of this project are as follows:
1. Menu
2. Order
3. Restaurant
4. Delivery

Human Users of this application:
1. Customers
2. Restaurant Manager
3. Chef
4. Delivery Driver

Relationship between users
1. Managers to chefs have one to many relation
2. Managers to Customers have many to many relation
3. Managers to Drivers have one to many relation
4. Drivers to Customers have many to many relation
5. Admin to Managers have one to many relation
6. Admin to Customers have one to many relation

The relationship between Domain and users:
1. Manager to Restaurant has one to many relation
2. Driver to Restaurant has many to many relation
3. Customers to Restaurant has many to many relation
4. Chefs to Restaurant has many to one relation
5. Customers to Orders have one to many relation
6. Chefs to Orders have one to many relation
7. Drivers to Orders have one to many relation
8. Managers to Orders have one to many relation
9. Customers to Address has many to many relation


Goals for Customers:
1. Search listing for Restaurants
2. View details of Restaurants
3. View Menu of Restaurants
4. Place orders

Goals for Chefs:
1. View all orders
2. Update Order status
3. View Menu items and Order items

Goals for Managers:
1. Add/Remove Drivers and Chefs
2. Add/Remove Menu items
3. View Menu items
4. Accept/Reject Orders
5. Assign Drivers to Orders
6. Assign Orders to Chefs

Goals for Drivers:
1. View Orders
2. Update delivery status
3. Accept/Reject order delivery 

Goals of Guest User:
1. Search for Restaurants
2. View Restaurant Details
3. View Menu of Restaurant

Goals of Admin:
1. Add/Remove Restaurant to listing
2. Add/Remove Manager
3. View Restaurant listing
 
Relationship between Domains:
1. Address to Orders have one to many relation
2. Property to appointment has one to many relation
3. Menu to Menu items have one to many relation
4. Order to Order items have one to many relation
5. Order item is a Menu Item
6. Delivery to Address has one to many relation
7. Order to Delivery is a many to one relation

