# Restaurant Ordering System
**CS67 — Final Group Project**

## Project Overview

Our Restaurant Ordering System is a Java-based application designed to simulate how customers and restaurant staff interact during the ordering process.

Our original goal was to create a simple program that could display a menu, take customer orders, and track their status. As development progressed, we expanded the system to support multiple restaurants using SQLite databases.

The application allows customers to browse different restaurant menus, place orders, make simulated payments, and receive receipts. Restaurant staff can manage orders, update menu items, and track inventory.

## Main Features

- **Multiple Restaurants:** Customers can select a restaurant and view its individual menu.
- **Restaurant Menus:** Food items, categories, and prices are stored using SQLite.
- **Customer Ordering:** Customers can select food items and quantities to create orders.
- **Payment and Receipts:** The program calculates totals and generates customer receipts.
- **Order Management:** Staff can view orders and update their statuses.
- **Inventory Management:** Tracks available stock and updates inventory as orders are placed.
- **Database Storage:** Uses SQLite to save restaurant menus, orders, and related information between sessions.

## Technologies Used

- **Java:** Main programming language used to develop the application.
- **SQLite:** Stores restaurant information, menus, inventory, and customer orders.

## Java Class Structure

| Class | Responsibility |
|---|---|
| `Main.java` | Starts the application. |
| `RestaurantMenu.java` | Handles user navigation and restaurant ordering. |
| `Restaurant.java` | Represents a restaurant. |
| `MenuItems.java` | Represents individual food and drink items. |
| `Customer.java` | Stores customer information. |
| `Order.java` | Manages items and quantities in an order. |
| `Inventory.java` | Handles inventory information. |
| `Payment.java` | Handles payment calculations. |
| `Receipt.java` | Generates customer receipts. |
| `DatabaseManager.java` | Manages SQLite connections and database operations. |

## Database Design

The application uses SQLite to store information that needs to remain available after the program closes.

Rather than creating a separate database for each restaurant, we use one database with related tables. Restaurant IDs connect restaurants to their menus and orders, while order IDs connect purchases to their individual items.

This allows the application to organize information for multiple restaurants without mixing up their records.

## Challenges and Learning Outcomes

Throughout development, our group worked on integrating separately developed Java classes and making sure the ordering, inventory, and database systems functioned together.

We gained experience with Java collections, SQL queries, relational databases, and collaborative development using GitHub.

The project also helped us understand the importance of testing, communication, and maintaining existing code when adding new features.

## Future Improvements

With more development time, we would like to explore:

- A graphical user interface.
- Customer accounts and order history.
- More advanced restaurant management tools.
- Additional reporting and sales analysis.



