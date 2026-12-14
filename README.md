# VK Food Court - Food Ordering App

A simple food ordering and billing app for a restaurant. Pick items from a picture menu, choose dine-in or parcel, and get a bill with GST and an order number.

## Features
- 24 menu items with category tabs (Breakfast, Rice & Biryani, Meals & Curries, Egg Items, Starters & Grill, Drinks)
- Veg / non-veg marker on every item
- Add, increase and decrease items in the order
- Table number for dine-in
- Parcel option with Rs.20 extra charge
- Bill with CGST (2.5%) and SGST (2.5%)
- Order number that increases after every confirmed order
- Works on phone and computer

## How to run
**Web app:** open `index.html` in any browser. No installation needed.

**Python version (optional):** `food_chatbot.py` is a chat-style version.
1. Install Python 3.
2. Run `python food_chatbot.py` (or open it in IDLE and press F5).

## Bill calculation
```
Subtotal = food total + parcel charge (Rs.20, parcel only)
CGST     = 2.5% of subtotal
SGST     = 2.5% of subtotal
Total    = subtotal + CGST + SGST
```

## Built with
HTML, CSS and JavaScript (web app). Python and Tkinter (chat version).

## Future ideas
- Real food photos for every item
- Save orders to a database
- Kitchen screen that shows new orders
