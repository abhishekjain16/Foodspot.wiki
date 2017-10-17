Welcome to the Accommodations wiki!

Group Members: Abhishek Jain, Sadaab Ali Gulani, Vivek Nair

Project Name: Accommodations

Problem Statement: 
It is tough to find your perfect house or apartment in your area and it is much tougher to sell or rent your place. There might be a case where you already have a house but you need a roommate?
This project is online housing search system in which you can search, post, buy, sell houses. 
1. Search for property based on your requirements.
2. Check different properties and its details. Along with images or videos.
3. Message seller from with the website.
4. Post your housing property on the website.
5. Get messages in your account and reply to them.
6. Schedule an appointment with prospective buyers/tenants for property showing.
7. Users can rate and review the seller.
8. Users can share the listing on social media.

Domain Objects of this project are as follows:
1. People
2. Schedule an appointment
3. Property

Human Users of this application:
1. Buyers
2. Sellers
3. Real Estate agents

Relationship between users:
1. Buyers to sellers have many to many relation
2. Buyers to agent have many to many relation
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
