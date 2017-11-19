Welcome to the Foodspot wiki!

Group Members: Abhishek Jain, Sadaab Ali Gulani, Vivek Nair

Project Name: Foodspot

Problem Statement: 
It would be a tiresome task to try out and find the best food joints near you, especially when you are new to a city or travelling. It is also a tough task to set up, manage and grow your restaurant business and reach out to the mass with your food.
Through this project, we attempt to make life easier for the restaurant owners and hungry food seekers. It is an online portal where people can find the best restaurants nearby and order food. It also allows the restaurant owners to host their restaurants online for wider reach and to manage their business in a better way. These are some of the activities which can be performed on the portal:
1. Search for best restaurants in an area you desire.
2. Check different restaurants and its details. Along with images or videos.
3. Order food online.
4. Post your restaurant on the website.
5. Manager can manage(add,delete and update) chefs and their details in your restaurant.
6. Manager can manage(add,delete and update) delivery drivers and their details in your restaurant.
7. Customers can rate and review the restaurant.
8. Chef can manage(add,delete and update) menu items on the menu.
9. Chef can check order items.
10. Driver can view order and update delivery status.
 

Domain Objects of this project are as follows:
1. Customers
2. Order
3. Restaurant
4. Delivery

Human Users of this application:
1. Customer
2. Restaurant Manager
3. Chef
4. Delivery Driver

Relationship between users:
1. Managers to chefs have one to many relation
2. Managers to Customers have many to many relation
3. Agent to seller have one to many relation

Relationship between Domain and users:
1. Sellers to property has many to many relation
2. Buyers to property has many to many relation
3. Agents to Property has one to many relation
4. Buyer to appointment has one to many relation
5. Seller to appointment has one to many relation
6. Agent to appointment has one to many relation

Goals for Buyer:
1. Search listing for properties
2. Contact Seller/Agent
3. Request for appointment

Goals for Seller:
1. Post a property
2. Reply to prospective buyer
3. Schedule an appointment

Goals for Agent:
1. Post a property on sellers behalf
2. Schedule an appointment
3. Contact buyer

Relationship between Domains:
1. Appointment and people have many to many relation
2. Property to appointment has one to many relation
