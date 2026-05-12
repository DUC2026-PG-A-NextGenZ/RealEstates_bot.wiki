# Telegram Bot Chat Flow – RealEstates Bot

## 1. Start Flow

User → `/start`

Bot:
> Welcome to RealEstates Bot 🏠  
> Find houses, apartments, and land easily.

### Main Menu
- View Properties
- Search Property
- Contact Agent
- About Us

---

# 2. View Properties Flow

User → `View Properties`

Bot:
> Choose Property Type

Options:
- House
- Apartment
- Land
- Villa

User selects `House`

Bot:
> Available Houses:
> 1. Modern House - $80,000
> 2. Luxury Villa - $150,000

Options:
- View Details
- Back to Menu

---

# 3. Search Property Flow

User → `Search Property`

Bot:
> Enter location or budget

User:
> Phnom Penh under $100,000

Bot:
> Searching properties...

Bot:
> Found 5 matching properties 🏘️

Options:
- View Property
- Contact Agent
- Back

---

# 4. Property Details Flow

User → `View Details`

Bot:
> Property Name: Modern House  
> Location: Phnom Penh  
> Price: $80,000  
> Bedrooms: 3  
> Bathrooms: 2

Options:
- Contact Agent
- Save Property
- Back

---

# 5. Contact Agent Flow

User → `Contact Agent`

Bot:
> Please enter your phone number or Telegram username.

User enters contact

Bot:
> Thank you! Our agent will contact you soon 📞

---

# 6. About Us Flow

User → `About Us`

Bot:
> RealEstates Bot helps users find properties quickly and easily through Telegram.

Options:
- Back to Menu

---

# 7. Error Handling Flow

If invalid input:

Bot:
> Invalid option ❌  
> Please choose from the menu.

---

# 8. End Flow

User → `/stop`

Bot:
> Thank you for using RealEstates Bot 🏠