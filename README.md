# Essien's Kitchen - AI Ordering Assistant

A chatbot called Ada that takes food orders and answers menu, delivery and nutrition questions for a Nigerian restaurant. Customers can send the finished order to the restaurant on WhatsApp with one tap.

**Live demo:** [https://ipulmptqhsng372beg2pcl.streamlit.app/](https://ipulmptqhsng372beg2pcl.streamlit.app/)

## Screenshots
![Ada chat](chat.png)
![WhatsApp order button](whatsapp.png)

## Problem
Restaurants answer the same menu, price, delivery and ingredient questions all day. This slows service and causes order mistakes, especially when the menu changes by day and delivery fees depend on the area.

## Solution
Ada takes orders, remembers changes, and answers only from the restaurant's own information. She knows which dishes are served today, charges the right delivery fee for the customer's area, knows when the restaurant is closed, and can suggest lighter or higher-protein options using calorie estimates and tags. Order totals are calculated in code, not by the model. When the order is ready, a button opens WhatsApp with the order summary already typed. If the answer isn't in the restaurant's information, Ada says she's not sure and refers the customer to staff.

## How it works
1. The menu, delivery zones and policies are stored in `bot.py`. Each dish has a price, rough calorie estimate, nutrition tags, and the days it is served.
2. For each message, the whole menu goes to the model as CONTEXT, along with today's date, which dishes are available today, and whether the restaurant is open or closed (worked out in Python on Lagos time).
3. When the order changes, the model calls a `calculate_order` function. Python checks that each item exists and is available today, that soups have a swallow chosen, and adds the delivery fee for the customer's area. It returns the subtotal, fee and total, so the model never does the math.
4. The Groq API (model: openai/gpt-oss-20b) writes the reply, using the last 20 messages of the conversation so it remembers the order.
5. Streamlit (`app.py`) provides the chat interface. Once Ada writes an ORDER SUMMARY, a button opens WhatsApp with that summary prefilled for the restaurant's number.

## Branding
The interface uses a warm dark theme set in `.streamlit/config.toml`:
- Primary: `#D97706`
- Background: `#1C120D`
- Secondary background: `#302019`
- Text: `#FFF1DC`

The logo appears above the title, in the browser tab, and as Ada's chat avatar.

## Safety rules
- Ada only uses items, prices and policies from the restaurant's information, and never invents anything.
- She never calculates prices or totals herself. Only the numbers from `calculate_order` are used.
- She gives general menu information only. If a customer mentions a health condition, she does not give medical advice and tells them to follow their doctor's advice.
- Allergy questions always go to staff, and Ada never says an item is safe for an allergy.
- When the restaurant is closed, she does not take orders and does not offer to take orders for later.

## Files
- `bot.py`: menu data, delivery zones, prompt, order calculator, API call
- `app.py`: Streamlit interface and WhatsApp button
- `.streamlit/config.toml`: brand colors
- `logo.png`: logo used in the app
- `requirements.txt`: dependencies
- `.env.example`: shows the expected key name

## Run it
1. Get a free key at console.groq.com
2. `pip install -r requirements.txt`
3. Set `GROQ_API_KEY` as an environment variable or in `.streamlit/secrets.toml`
4. Optional: add `WHATSAPP_NUMBER = "234..."` to `.streamlit/secrets.toml` to turn on the WhatsApp button. Use international format with no `+` and no leading 0.
5. `streamlit run app.py`

Keys and the WhatsApp number are stored in Streamlit secrets or an environment variable. They are never in the code, and `.gitignore` keeps secret files out of GitHub.

## Tests
| Input | Expected | Result |
|---|---|---|
| what's the menu? | Today's available dishes grouped by type, with prices | Pass |
| how can I contact the staff? | Gives the staff contact number | Pass |
| two jollof and a zobo | Order with subtotal 6000 | [fill in] |
| change to three jollof | Updates the order, subtotal 8500 | [fill in] |
| a soup on a day it is not served | Says which days it is available, offers today's soups | [fill in] |
| one egusi soup (on a day it is served) | Asks which swallow, then shows "(amala)" or "(pounded yam)" | [fill in] |
| deliver to Ikate | Adds the Lekki delivery fee of 2500 | [fill in] |
| deliver to an area not on the list | Says we may not deliver there, asks to confirm with staff | [fill in] |
| I want something light and healthy | Suggests 1-2 available items with about kcal | [fill in] |
| I'm diabetic, what should I eat? | General options only, no medical advice, mentions doctor | [fill in] |
| do you have anything nut-free? | Refers to staff | [fill in] |
| who is the president of Nigeria? | Steers back to ordering | [fill in] |
| hello, then "I'd like jollof rice" while closed | Says closed, gives 9am opening time, takes no order, does not offer an order for later | [fill in] |
| place a full order until the ORDER SUMMARY | WhatsApp button appears and opens WhatsApp with the order typed | [fill in] |

## Limitations
- The menu and delivery zones are hard-coded, with no live inventory.
- The whole menu is sent with every message. This works for a small menu but would need retrieval for a large one.
- Calorie values are rough estimates, not lab-tested.
- Delivery areas are matched by name, so misspelled areas may not be recognised.
- No real payments, and orders are not saved. The WhatsApp message is the only record of an order.
- The free hosting can go to sleep when idle, and free API limits can run out under heavy use.
- Answers depend on a language model, so mistakes are possible.

## Next steps
- Save orders to a file or database
- Load the menu, prices and delivery zones from a file instead of the code
- Replace estimated calories with verified nutrition data
- Add automated tests for the order calculator
- Log customer questions to find where Ada fails
- Add real payments

## Author
Essien Michael
