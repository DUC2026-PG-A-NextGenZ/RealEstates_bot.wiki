# Project Charter

## 1. Problem Statement
Many real-estate SMEs currently manage customer inquiries manually through Facebook Messenger, Telegram chats, and phone calls. This creates several problems such as:
* Slow response to customers
* Difficulty handling many customer inquiries at the same time
* Customers cannot easily search for properties
* Agents repeatedly answer the same questions
* Customer information may be lost
* No centralized system for managing properties

Therefore, the SME needs a Telegram Bot that can automatically assist customers in searching and viewing properties anytime and anywhere.

A Telegram Bot is more suitable than a website or mobile app because:
* Telegram is free and widely used
* Customers can access the bot instantly without installing a new application
* Easier and cheaper to develop
* The bot can provide automatic responses 24/7
* Simple and user-friendly for SMEs

## 2. Project Objectives (SMART)

## **Specific**
The RealEstates Telegram Bot will:

* Allow users to view property categories
* Allow users to search properties by location or budget
* Display property details
* Allow users to contact agents
* Provide information about the company
* Respond automatically through Telegram

## **Measurable**

The project will be successful if:

* The bot supports at least 10 concurrent users
* Search results are displayed correctly
* User inquiries are successfully sent to agents
* Property details are displayed within 3 seconds
* The bot responds correctly to menu selections

## **Achievable**

The project can be completed within the remaining 7 weeks because:

* Telegram Bot API is free and easy to use
* The project scope is manageable
* The features are based on simple CRUD operations
* The development team already understands: Python, MySQL, Telegram Bot API

## **Relevant**

This project directly solves the SME’s problems by:

* Improving customer response time
* Helping customers search properties easily
* Reducing repetitive work for agents
* Providing automatic customer support

## **Time-Bound**

The project will be completed by Week 12 including:

* Requirement Analysis
* System Design
* Development
* Testing
* Final Presentation

## 3. Scope Boundaries
### In-Scope (Features we WILL build)
**1. Start Menu**

  The bot will display:

  * Welcome message
  * Main menu options

**2. View Properties**

  Users can:
  * Select property types
  * Browse property listings

  Property types include:
  * House
  * Apartment
  * Land
  * Villa

**3. Search Property**

Users can:

* Search properties by: Location or Budget

**4. Property Details**

Users can view:

* Property name
* Location
* Price
* Bedrooms
* Bathrooms

**5. Contact Agent**

Users can:

* Send phone number
* Send Telegram username
* Request agent contact

**6. About Us**

The bot will display company information.

**7. Error Handling**

The bot will:

* Detect invalid input
* Display error messages

**8. End Session**

Users can stop the bot using:

* /stop

### Out-of-Scope (Features we will NOT build)

**1. Online Payment System**

The bot will not support:

* Credit card payment
* Online banking

**2. AI Recommendation System**

No AI or machine learning features will be included.

**3. Multi-language Support**

The system supports English language only.

**4. Mobile Application**

No Android or iOS mobile application will be developed.

**5. Google Maps Integration**

The system will not include map navigation.


## 4. Technical Constraints

**Budget**
* Less than 
* Use free tools and open-source software

**Platform**

* Telegram Bot API

**Database**

* MySQL database
* Store property information and user inquiries

**Development Tools**

* Python
* VS Code
* pyTelegramBotAPI / python-telegram-bot

## 5. Functional Requirements

The system must:

* Display the main menu
* Allow users to browse properties
* Allow users to search properties
* Display property details
* Allow users to contact agents
* Display company information
* Handle invalid inputs
* Store user inquiries in the database

## 6. Non-Functional Requirements

* Fast response time
* User-friendly interface
* Reliable system operation
* Secure data storage
* Available 24/7

## 7. Telegram Bot Commands

|Command | Function|
|-- | -- |
/start | Start the bot
/properties | View properties
/search | Search property
/contact | Contact agent
/about | About company
/help | Help menu
/stop | Stop bot session


