# Software Requirements Specification (SRS)

## Project Name
Real Estate Telegram Bot

## Date
May 23rd, 2026

## Document Version
v1.0

---

# 1. Target User Personas

# 1.1 Persona: Seller

## Seller1

### User Feedback
As a property seller, I think the Telegram Bot is useful for promoting properties online. However, I would like the system to allow sellers to upload more property images because buyers often ask for additional photos before making a decision.

### Key Problems Identified
- Limited property image uploads
- Buyers request more visual information
- Difficult to fully present property details

### Suggested Improvements
- Increase image upload limits
- Support video uploads
- Add image gallery management

---

## Seller2

### User Feedback
Sometimes it is difficult to manage multiple property listings at the same time. I would like the bot to provide a dashboard or management feature where sellers can easily edit, update, or remove property listings.

### Key Problems Identified
- Difficult listing management
- No centralized seller dashboard
- Time-consuming property updates

### Suggested Improvements
- Add seller management dashboard
- Allow quick property editing
- Add property status management

---

## Seller3

### User Feedback
I noticed that many buyers contact sellers at inappropriate times, including late at night. It would be helpful if the bot could support automatic replies or display seller availability hours.

### Key Problems Identified
- Buyers contact sellers outside working hours
- Communication interruptions
- Delayed responses

### Suggested Improvements
- Add auto-reply functionality
- Display seller working hours
- Add scheduled contact options

---

## Seller4

### User Feedback
I think the location feature should be improved for sellers as well. Sometimes it is difficult to explain the exact property location to buyers. Adding Google Maps integration would help sellers share accurate locations more easily.

### Key Problems Identified
- Difficult location sharing
- Buyers cannot easily find properties
- Lack of navigation support

### Suggested Improvements
- Add Google Maps integration
- Support live location sharing
- Add navigation links

---

### Seller Background
- Real estate agents
- Property owners
- Apartment managers
- Land sellers

### Seller Goals
- Promote properties faster
- Communicate easily with buyers
- Increase sales opportunities
- Manage property listings efficiently

### Seller Pain Points
- Buyers contact agents outside working hours
- Difficult to manage many property listings
- Some buyers request incomplete information
- Property locations are not always easy to explain

---

# 2. Persona: Buyer

## 2.1 Buyer1

### User Feedback
Based on my experience using the bot, I think the application is already quite good. However, I noticed that when searching for a house location, the bot does not provide a Google Maps link, which makes it difficult to find the exact place.

In addition, contacting the agent can sometimes be inconvenient because they may not be available during non-working hours. It would be much better if the bot could directly provide the map location so users can easily visit the property by themselves.

### Key Problems Identified
- No Google Maps integration
- Difficult property navigation
- Limited communication with agents

### Suggested Improvements
- Add Google Maps links
- Provide direct location sharing
- Improve self-navigation support

---

## 2.2 Buyer2

### User Feedback
Another point that should be improved is the contact process with the agent. Currently, when I try to contact an agent, I cannot reach them directly. Instead, the system asks me to leave my phone number so the agent can contact me later.

This process is quite inconvenient because when customers are interested in buying land or a house, they usually want to contact the agent immediately for faster communication. It would be much better if, after clicking the “Buy Now” or contact button, the agent’s phone number could be shown directly so users can call them right away.

### Key Problems Identified
- Delayed communication process
- No direct contact support
- Slower response time

### Suggested Improvements
- Show direct phone numbers
- Add Telegram direct chat button
- Add instant call functionality

---

## 2.3 Buyer3

### User Feedback
As a user of the Real Estate Bot, I have noticed some areas that still need improvement. One of the main issues is the property search feature, which is not always accurate or effective. Sometimes users cannot find the exact property they are looking for.

I would like the search functionality to be improved because it can help users save time and make the overall experience more convenient and efficient.

### Key Problems Identified
- Weak search accuracy
- Limited filtering options
- Difficult property discovery

### Suggested Improvements
- Improve search algorithms
- Add advanced filters
- Support search by district, province, and price range

---

## 2.4 Buyer4

### User Feedback
Yes, I would also like to add another comment regarding the “View Details” section. When users open the detailed information of a house or apartment, there are usually too few photos provided.

Because of this, it becomes difficult for users to clearly understand the property and decide whether they are interested or satisfied with it. I think adding more photos and detailed information would help users make decisions more easily and improve the overall user experience.

### Key Problems Identified
- Insufficient property images
- Lack of detailed information
- Difficult decision-making process

### Suggested Improvements
- Add more property photos
- Include video tours
- Add complete property specifications

---

## 2.5 Buyer5

### User Feedback
For me, the real estate features are already quite good overall. However, another important point is the language support. In Cambodia, there are many Chinese users and investors who are interested in real estate.

It would be a great improvement if the system could also support the Chinese language. This could help attract more Chinese customers and make communication easier for users who are more comfortable using Chinese.

### Key Problems Identified
- Limited language support
- Difficult access for Chinese users

### Suggested Improvements
- Add Chinese language support
- Support multi-language interface
- Improve accessibility for foreign investors

---

## 2.6 Buyer6

### User Feedback
I would also like to suggest another improvement regarding the location selection feature in the Real Estate Telegram Bot. When users are asked to choose between properties in Phnom Penh or in the provinces, the options are still too general.

For example, in Phnom Penh, the system does not clearly specify the exact areas or districts such as Chaom Chau, Tuol Kork, or other locations. The same issue happens with the provinces, where users can only choose “province” without seeing which specific provinces are available.

I think it would be much more convenient if the bot could provide more detailed location options so users can search for properties more easily and accurately.

### Key Problems Identified
- General location categories
- No district-level filtering
- Difficult location selection

### Suggested Improvements
- Add district/sub-district filters
- Add province selection lists
- Improve location categorization

---

# 3. Additional Buyer Feedback

## 3.1 Buyer7

### User Feedback
Sometimes the property prices are not updated regularly, which can confuse users when contacting agents.

### Suggested Improvements
- Add real-time price updates
- Show property availability status
- Display "Sold" or "Unavailable" labels

---

## 3.2 Buyer8

### User Feedback
I would like the bot to save my favorite properties so I can view them later without searching again.

### Suggested Improvements
- Add favorite/save property feature
- Add user history tracking
- Add personalized recommendations

---

## 3.3 Buyer9

### User Feedback
The bot should support property comparisons so users can compare prices, locations, and features more easily.

### Suggested Improvements
- Add property comparison tools
- Show side-by-side property details
- Add recommendation system

---

# 4. Functional Requirements Summary

| Requirement ID | Feature Name | Priority | Other |
| --- | --- | --- | --- |
| REQ-01 | Google Maps Integration | High | &#10004;   <!-- ✔ --> |
| REQ-02 | Direct Agent Contact | High | &#10004;   <!-- ✔ --> |
| REQ-03 | Advanced Property Search | High | &#10004;   <!-- ✔ --> |
| REQ-04 | Multi-language Support | Medium |  &#10060;   <!-- ❌ --> |
| REQ-05 | Detailed Property Gallery | Medium |  &#10004;   <!-- ✔ --> |
| REQ-06 | District & Province Filtering | High |  &#10004;   <!-- ✔ --> |
| REQ-07 | Favorite Property Feature | Medium |   &#10004;   <!-- ✔ --> |
| REQ-08 | Property Comparison System | Medium |  &#10060;   <!-- ❌ --> |
| REQ-09 | Real-time Availability Status | Medium |  &#10060;   <!-- ❌ --> |
| REQ-10 | Seller Property Dashboard | Medium |  &#10060;   <!-- ❌ --> |
| REQ-11 | Property Image & Video Upload | High |​​  &#10060;   <!-- ❌ --> |
| REQ-12 | Auto Reply & Working Hours | Medium |  &#10004;   <!-- ✔ --> |
| REQ-13 | Property Status Management | Medium | &#10060;   <!-- ❌ --> |
| REQ-14 | Seller Location Sharing | High |  &#10060;   <!-- ❌ --> |
| REQ-15 | Quick Property Editing | Medium |   &#10060;   <!-- ❌ --> |
---

# 5. Conclusion

Based on the user interviews, the Real Estate Telegram Bot already provides useful features for buyers and sellers. However, several improvements are still needed to enhance usability, communication, property search accuracy, and user convenience.

The most important improvements identified by users include:
- Google Maps integration
- Better search functionality
- Direct agent communication
- More detailed property information
- Multi-language support
- Better location filtering

Implementing these features can significantly improve the user experience and increase the effectiveness of the Real Estate Telegram Bot.