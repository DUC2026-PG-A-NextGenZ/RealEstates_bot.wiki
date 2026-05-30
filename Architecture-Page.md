# Real Estate Bot Architecture

## Overview

The Real Estate Bot is a chatbot-based platform that allows buyers, sellers, and agents to interact with property listings. Sellers can publish properties, buyers can search properties and save favorites, while agents can manage and assist with property listings.

---

# Physical Entity-Relationship Diagram (ERD)

## Entity: User

| Field Name | Data Type | Key |
|------------|------------|-----|
| UserID | INT | PK |
| FullName | VARCHAR(100) | |
| Email | VARCHAR(100) | UNIQUE |
| Phone | VARCHAR(20) | |
| Role | VARCHAR(20) | |
| CreatedAt | DATETIME | |

### Description

Stores information about all users of the system including buyers, sellers, and administrators.

---

## Entity: Property

| Field Name | Data Type | Key |
|------------|------------|-----|
| PropertyID | INT | PK |
| SellerID | INT | FK |
| AgentID | INT | FK |
| Title | VARCHAR(255) | |
| Description | TEXT | |
| Price | DECIMAL(12,2) | |
| Address | VARCHAR(255) | |
| PropertyType | VARCHAR(50) | |
| Status | VARCHAR(20) | |
| CreatedAt | DATETIME | |

### Description

Stores property listings posted by sellers and managed by agents.

---

## Entity: Agent

| Field Name | Data Type | Key |
|------------|------------|-----|
| AgentID | INT | PK |
| FullName | VARCHAR(100) | |
| Email | VARCHAR(100) | |
| Phone | VARCHAR(20) | |
| LicenseNumber | VARCHAR(50) | |
| CreatedAt | DATETIME | |

### Description

Stores information about real estate agents who manage properties.

---

## Entity: FavoriteProperty

| Field Name | Data Type | Key |
|------------|------------|-----|
| FavoriteID | INT | PK |
| BuyerID | INT | FK |
| PropertyID | INT | FK |
| SavedAt | DATETIME | |

### Description

Junction table that stores properties saved by buyers.

---

## Entity: ChatHistory

| Field Name | Data Type | Key |
|------------|------------|-----|
| ChatID | INT | PK |
| UserID | INT | FK |
| UserMessage | TEXT | |
| BotResponse | TEXT | |
| CreatedAt | DATETIME | |

### Description

Stores chatbot conversations between users and the Real Estate Bot.

---

# Relationships

## User and Property

**Relationship Type:** One-to-Many (1:M)

- One seller can post many properties.
- One property belongs to one seller.

**Foreign Key:**

```sql
Property.SellerID → User.UserID
```

---

## Agent and Property

**Relationship Type:** One-to-Many (1:M)

- One agent can manage many properties.
- One property is assigned to one agent.

**Foreign Key:**

```sql
Property.AgentID → Agent.AgentID
```

---

## User and ChatHistory

**Relationship Type:** One-to-Many (1:M)

- One user can have many chat records.
- Each chat record belongs to one user.

**Foreign Key:**

```sql
ChatHistory.UserID → User.UserID
```

---

## User and Property (Favorites)

**Relationship Type:** Many-to-Many (M:N)

- One buyer can save many properties.
- One property can be saved by many buyers.

Implemented using the junction table **FavoriteProperty**.

**Foreign Keys:**

```sql
FavoriteProperty.BuyerID → User.UserID
FavoriteProperty.PropertyID → Property.PropertyID
```

---

# Complete ERD Diagram

```text
+-------------------+
|       User        |
+-------------------+
| PK UserID         |
| FullName          |
| Email             |
| Phone             |
| Role              |
| CreatedAt         |
+-------------------+
         |
         | 1
         |
         | M
+-------------------+
|     Property      |
+-------------------+
| PK PropertyID     |
| FK SellerID       |
| FK AgentID        |
| Title             |
| Description       |
| Price             |
| Address           |
| PropertyType      |
| Status            |
| CreatedAt         |
+-------------------+
         ^
         |
         | M
         |
         | 1
+-------------------+
|      Agent        |
+-------------------+
| PK AgentID        |
| FullName          |
| Email             |
| Phone             |
| LicenseNumber     |
| CreatedAt         |
+-------------------+

+-------------------+
| FavoriteProperty  |
+-------------------+
| PK FavoriteID     |
| FK BuyerID        |
| FK PropertyID     |
| SavedAt           |
+-------------------+

+-------------------+
|    ChatHistory    |
+-------------------+
| PK ChatID         |
| FK UserID         |
| UserMessage       |
| BotResponse       |
| CreatedAt         |
+-------------------+
```

---

# Primary Keys

- UserID
- PropertyID
- AgentID
- FavoriteID
- ChatID

---

# Foreign Keys

- Property.SellerID → User.UserID
- Property.AgentID → Agent.AgentID
- FavoriteProperty.BuyerID → User.UserID
- FavoriteProperty.PropertyID → Property.PropertyID
- ChatHistory.UserID → User.UserID

---

# Database Summary

| Table | Purpose |
|---------|---------|
| User | Stores buyers, sellers, and administrators |
| Property | Stores real estate listings |
| Agent | Stores information about real estate agents |
| FavoriteProperty | Stores buyer saved properties |
| ChatHistory | Stores chatbot conversations |