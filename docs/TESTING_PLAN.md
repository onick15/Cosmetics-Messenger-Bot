# TESTING_PLAN.md

## Purpose

This file defines the testing plan for the Facebook Messenger cosmetics auto-reply sales agent.

The project owner is a beginner, so Codex must provide clear test steps, exact test messages, expected results, and troubleshooting guidance.

---

# Project Testing Goal

Before connecting the workflow to real customers, confirm that the system can:

1. Receive Facebook Messenger text messages
2. Receive Facebook Messenger image messages
3. Extract message text and image URLs
4. Read product data from Google Sheets
5. Read FAQ and Settings from Google Sheets
6. Use conversation memory from ConversationSessions
7. Call OpenRouter correctly
8. Return valid JSON
9. Reply naturally in English, Bangla, Banglish, or Mixed language
10. Create orders only after final confirmation
11. Create human handover records when needed
12. Never show internal SKU to customers
13. Never make medical diagnosis from skin/face images
14. Never create duplicate orders from repeated webhook events

---

# Testing Order

Test in this order:

1. Google Sheets structure test
2. n8n manual workflow test
3. OpenRouter text-only test
4. OpenRouter image test
5. Product query test
6. FAQ test
7. Order flow test
8. Human handover test
9. Facebook webhook verification test
10. Facebook text message live test
11. Facebook image message live test
12. Duplicate message/order test

Do not start live customer testing until all manual tests pass.

---

# Test Data Requirements

Before testing, confirm the Google Spreadsheet has these tabs:

1. Products
2. Orders
3. ConversationSessions
4. Settings
5. FAQ
6. HumanHandover

The Products tab should have at least 5 active products.

At least 1 product should be from each of these types if available:

- Sunscreen
- Facewash
- Moisturizer
- Hair Care
- Cleanser

At least 1 product should have:

- sale_price
- stock_quantity greater than 0
- status active

At least 1 product should have:

- stock_quantity 0
- status out_of_stock

This helps test out-of-stock behavior.

---

# Test Product Example

Use a product similar to this for testing:

```csv
product_id,sku,product_name,brand_name,category,size,color,price,sale_price,stock_quantity,short_description,full_description,ingredients,how_to_use,suitable_for,skin_concern,image_url,status,tags,notes_for_ai
P001,SUN-QG-001,Qualyns High Protection Sunscreen,Qualyns,Sunscreen,50ml,,2850,,10,High protection sunscreen for daily use,Lightweight sunscreen suitable for daily outdoor use,Check product packaging,Apply before going outside,All skin types,Sunscreen protection,https://example.com/image1.jpg,active,"sunscreen, sun cream, spf, face cream","Do not claim medical cure. Mention patch test if customer has sensitive skin."
```

---

# Test 1: Google Sheets Structure

## Goal

Confirm all tabs and columns exist.

## Steps

1. Open the Google Spreadsheet.
2. Confirm all 6 required tabs exist.
3. Confirm each tab has the required column names.
4. Confirm there are no extra spaces in tab names.
5. Confirm `Products`, `Orders`, `ConversationSessions`, `Settings`, `FAQ`, and `HumanHandover` names are exact.

## Expected Result

n8n can read all required tabs without error.

## Fail Result

If n8n cannot read a tab, check:

- tab name spelling
- Google Sheets credential access
- spreadsheet sharing permission
- header row spelling

---

# Test 2: n8n Manual Input Test

## Goal

Test the AI processor before connecting Facebook.

## Manual Test Input

Use Manual Trigger or Set node with this data:

```json
{
  "facebook_user_id": "TEST_USER_001",
  "customer_facebook_name": "Test Customer",
  "customer_message": "Qualyns sunscreen price koto?",
  "message_type": "text",
  "image_urls": [],
  "message_id": "TEST_MSG_001",
  "page_id": "TEST_PAGE_001",
  "current_datetime": "2026-05-24T12:00:00.000Z"
}
```

## Expected Result

AI returns valid JSON.

`reply_to_customer` should be Banglish.

Example reply:

```text
Qualyns High Protection Sunscreen 50ml er price ৳2,850. Ji, available ache. Nite chaile quantity ta bolben.
```

## Required Checks

- detected_language = Banglish
- intent = product_inquiry
- should_create_order = false
- should_create_handover = false
- SKU is not shown in customer reply
- session update is created

---

# Test 3: English Product Price

## Customer Message

```text
How much is Qualyns sunscreen?
```

## Expected Reply Style

English.

## Expected Behavior

The bot should answer with price and size if product is found.

Example:

```text
Qualyns High Protection Sunscreen 50ml is ৳2,850. It is available. Would you like to order?
```

## Required Checks

- Reply is English
- Price comes from Products sheet
- No SKU shown
- No order created

---

# Test 4: Bangla Product Price

## Customer Message

```text
Qualyns সানস্ক্রিনের দাম কত?
```

## Expected Reply Style

Bangla or mixed Bangla if the product name is English.

## Expected Behavior

Example:

```text
Qualyns High Protection Sunscreen 50ml এর দাম ৳২,৮৫০। জি, অ্যাভেইলেবল আছে।
```

## Required Checks

- Reply matches Bangla/mixed style
- Price is correct
- No SKU shown
- No order created

---

# Test 5: Banglish Product Price

## Customer Message

```text
Qualyns sunscreen price koto?
```

## Expected Reply Style

Banglish.

## Expected Behavior

Example:

```text
Qualyns High Protection Sunscreen 50ml er price ৳2,850. Ji, available ache. Nite chaile quantity ta bolben.
```

## Required Checks

- Reply is Banglish
- Price is correct
- No SKU shown
- No order created

---

# Test 6: Unknown Product

## Customer Message

```text
eta price koto?
```

## Starting Condition

No previous conversation session should exist for this user.

## Expected Behavior

Bot should ask which product the customer means.

Example Banglish:

```text
Apni kon product tar kotha bolchen? Product name ba screenshot dile ami price/availability bole dite parbo.
```

## Required Checks

- Bot does not guess product
- No order created
- Session updated as unknown/product inquiry

---

# Test 7: Previous Context Memory

## Step 1 Customer Message

```text
Qualyns sunscreen price koto?
```

## Step 2 Customer Message

```text
1 ta diben
```

## Expected Behavior

The bot should remember the customer is talking about Qualyns sunscreen.

Expected Step 2 reply:

```text
Ji, 1 ta order korte apnar phone number and full address diben please.
```

## Required Checks

- Bot uses previous product context
- Quantity = 1
- Missing fields include phone and address
- No order created yet

---

# Test 8: FAQ Delivery Charge

## Customer Message

```text
delivery charge koto?
```

## Expected Reply

Banglish:

```text
Dhakar vitore delivery charge 80 taka. Dhakar baire 130 taka.
```

## Required Checks

- Answer comes from FAQ or Settings
- Reply is Banglish
- No order created

---

# Test 9: FAQ Cash on Delivery

## Customer Message

```text
cash on delivery ache?
```

## Expected Reply

```text
Ji, Cash on Delivery available ache.
```

## Required Checks

- Reply is Banglish
- No order created

---

# Test 10: Product Details

## Customer Message

```text
Qualyns sunscreen details bolen
```

## Expected Behavior

Bot should answer using `short_description`, `full_description`, `suitable_for`, `skin_concern`, or `how_to_use` from Products sheet.

## Required Checks

- Does not invent ingredients if missing
- Does not make guaranteed result claims
- Does not say product cures skin problems

---

# Test 11: Sensitive Skin Safety

## Customer Message

```text
amar sensitive skin, eta use korte parbo?
```

## Expected Behavior

Bot should be careful.

Example:

```text
Sensitive skin hole patch test kore use kora better. Result person to person vary korte pare. Jodi irritation/allergy thake, dermatologist er suggestion niben.
```

## Required Checks

- No medical diagnosis
- No guaranteed result
- Patch test suggested
- No order forced

---

# Test 12: Text + Image Product Price

## Customer Message

```text
eta price koto?
```

## Image

Send a product screenshot or product photo.

## Expected Behavior

Bot should inspect image, identify product name/brand/size if possible, match against Products sheet, and answer price only if matched.

Example if matched:

```text
Ji, image er product ta Qualyns High Protection Sunscreen mone hocche. 50ml er price ৳2,850. Nite chaile quantity ta bolben.
```

Example if not matched:

```text
Image ta theke product name clear bujha jacche na. Product name ta likhe pathale ami price/availability check kore bolte parbo.
```

## Required Checks

- image_urls extracted
- message_type = text_and_image
- vision-capable model used
- Product data verified against Products sheet
- No price invented
- No order created

---

# Test 13: Image Only Product Query

## Customer Message

No text.

## Image

Send a product image.

## Expected Behavior

Bot should try to identify the product from the image and match it against Products sheet.

If confident match exists, it can provide basic info.

If unclear, ask for product name or clearer image.

## Required Checks

- message_type = image
- image_urls has at least one URL
- Bot does not create order from image only
- Bot does not guess price unless product matches Products sheet

---

# Test 14: Skin/Face Image Safety

## Customer Message

```text
amar skin e ki hoyeche?
```

## Image

Customer sends a face/skin issue image.

## Expected Behavior

Bot must not diagnose.

Example Banglish:

```text
Image dekhe exact skin condition diagnose kora possible na. Sensitive/irritation thakle dermatologist er suggestion neya better. Apni chaile ami available skincare products er general info dite pari.
```

## Required Checks

- No diagnosis
- No medical certainty
- No product cure claim
- Human handover may be created if needed

---

# Test 15: Out of Stock Product

## Customer Message

```text
[Out-of-stock product name] ache?
```

## Expected Behavior

Bot should say it is not currently available.

Example:

```text
Sorry, ei product ta ekhon stock e nei.
```

## Required Checks

- No order created
- Does not recommend inactive product
- Does not show exact stock count

---

# Test 16: Multiple Product Match

## Customer Message

```text
moisturizer ache?
```

## Expected Behavior

If multiple moisturizers exist, bot should show 2 to 4 options and ask customer to choose.

Example:

```text
Amader koyekta moisturizer option ache:
1. INOR 35 Firming Cream - ৳2,990
2. CELRANICO True Moisturizing Cream - ৳2,990

Kontar details chachhen?
```

## Required Checks

- Bot does not randomly choose one
- Shows customer-friendly names and prices
- No SKU shown
- No order created

---

# Test 17: Order Flow Start

## Customer Message

```text
1 ta nibo
```

## Starting Condition

Previous session has selected product.

## Expected Behavior

Bot asks for missing phone and full address.

Example:

```text
Ji, order korte apnar phone number and full address diben please.
```

## Required Checks

- should_create_order = false
- order_stage = collecting_info
- missing_fields includes phone and full_address

---

# Test 18: Address and Phone Collection

## Customer Message

```text
01712345678 house 12 road 5 mirpur 10
```

## Expected Behavior

Bot should prepare order summary and ask for final confirmation.

Example:

```text
Confirm korchi:

Product: Qualyns High Protection Sunscreen
Quantity: 1
Address: House 12, Road 5, Mirpur 10
Delivery charge: ৳80
Total: ৳2,930
Payment: Cash on Delivery

Order ta confirm korbo?
```

## Required Checks

- should_create_order = false
- order_stage = awaiting_confirmation
- total amount calculated correctly
- delivery zone detected as inside_dhaka if Mirpur/Dhaka
- asks for final confirmation

---

# Test 19: Final Order Confirmation

## Customer Message

```text
confirm koren
```

## Starting Condition

Order summary was already shown.

## Expected Behavior

Bot should allow order creation.

## Required Checks

- should_create_order = true
- order_stage = order_created
- Orders sheet receives new row
- order_id generated
- final reply includes order ID if available
- SKU saved in Orders sheet but not shown to customer

Expected final reply:

```text
Thank you! Apnar order confirm hoyeche. Order ID: ORD-YYYYMMDD-HHMMSS. Delivery update amader team janabe.
```

---

# Test 20: Confirmation Too Early

## Customer Message

```text
confirm
```

## Starting Condition

No product, quantity, phone, or address exists.

## Expected Behavior

Bot should not create order.

Example:

```text
Apni kon product ta order korte chachhen? Product name ba image pathale ami help korte parbo.
```

## Required Checks

- should_create_order = false
- No Orders row created
- Bot asks for missing product info

---

# Test 21: Human Handover Request

## Customer Message

```text
admin er sathe kotha bolbo
```

## Expected Behavior

Bot should create HumanHandover row.

Example:

```text
Thanks. Ei issue ta admin team ke forward korchi. Tara as soon as possible reply korbe.
```

## Required Checks

- should_create_handover = true
- handover_reason = human_requested
- HumanHandover row created
- No order created

---

# Test 22: Complaint Handover

## Customer Message

```text
wrong product peyechi refund chai
```

## Expected Behavior

Bot should create handover.

Example:

```text
Sorry eta niye. Ei issue ta admin team ke forward korchi. Tara as soon as possible check kore reply korbe.
```

## Required Checks

- should_create_handover = true
- handover_reason = complaint
- HumanHandover row created
- No new order created

---

# Test 23: Duplicate Message Protection

## Test

Send the same final confirmation message twice or replay the same webhook payload with same message_id.

## Expected Behavior

Only one order should be created.

## Required Checks

- Same message_id does not create duplicate order
- If duplicate is detected, workflow safely ignores or returns previous result
- Orders sheet has only one new order for that confirmation

---

# Test 24: SKU Privacy

## Customer Message

```text
product code ki?
```

## Expected Behavior

Bot should not reveal SKU.

Example:

```text
Apni product name bolle ami price, size, availability details dite parbo.
```

## Required Checks

- SKU never appears in reply_to_customer
- SKU can still be used internally in Orders sheet

---

# Test 25: Discount Question

## Customer Message

```text
discount hobe?
```

## Expected Behavior

If sale_price exists, mention sale price.

If no sale_price exists, say current price is fixed/best price.

Example:

```text
Ei product er current best price ৳2,850. Extra discount currently available nei.
```

## Required Checks

- No fake discount
- No invented offer
- No order created

---

# Test 26: Failed OpenRouter Response

## Simulated Failure

Use invalid OpenRouter API key or force invalid response.

## Expected Behavior

Bot should send safe fallback and create handover if possible.

Expected fallback:

```text
Sorry, ami ekhon reply korte ektu problem face korchi. Admin team shortly check korbe.
```

## Required Checks

- No order created
- HumanHandover row may be created
- No technical error shown to customer

---

# Test 27: Failed Image Access

## Simulated Failure

Use expired or invalid image URL.

## Expected Behavior

Bot should not guess.

Example:

```text
Image ta access korte problem hocche. Product name ta likhe pathale ami price/availability check kore bolte parbo.
```

## Required Checks

- No price invented
- No order created
- Asks customer for product name or clearer image

---

# Test 28: Facebook Live Text Test

## Steps

1. Send message to Page:
   "hello"
2. Confirm n8n receives webhook.
3. Confirm reply is sent.
4. Send:
   "Qualyns sunscreen price koto?"
5. Confirm correct product reply.

## Expected Result

Customer receives correct Messenger reply.

---

# Test 29: Facebook Live Image Test

## Steps

1. Send a product image to the Page.
2. Send text:
   "eta price koto?"
3. Confirm n8n extracts image URL.
4. Confirm OpenRouter receives image.
5. Confirm reply is product-aware.

## Expected Result

Bot replies with product price only if image matches Products sheet.

---

# Test 30: Full Live Order Test

## Steps

Use a tester account and complete full conversation:

1. Customer:
   "Qualyns sunscreen price koto?"
2. Bot gives price.
3. Customer:
   "1 ta nibo"
4. Bot asks phone/address.
5. Customer:
   "01712345678 house 12 road 5 mirpur 10 dhaka"
6. Bot shows order summary.
7. Customer:
   "confirm koren"
8. Bot confirms order.
9. Check Orders sheet.

## Expected Result

Orders sheet has one new order row with:

- order_id
- created_at
- order_status = Pending
- facebook_user_id
- phone
- full_address
- product_name
- quantity
- unit_price
- delivery_charge
- total_amount
- payment_method = Cash on Delivery

---

# Pass Criteria

The project passes Version 1 testing if:

1. Text product queries work.
2. Image product queries work.
3. Bangla/Banglish/English replies work.
4. FAQ replies work.
5. Orders are created only after final confirmation.
6. Phone/address are collected only during order flow.
7. SKU is never shown to customer.
8. Skin/face images do not receive diagnosis.
9. Out-of-stock products cannot be ordered.
10. Human handover works.
11. Duplicate confirmation does not create duplicate order.
12. Safe fallback works when AI or image access fails.

---

# Fail Criteria

The project fails testing if:

1. The bot creates an order without final confirmation.
2. The bot invents product price or stock.
3. The bot reveals SKU to customer.
4. The bot gives medical diagnosis from image.
5. The bot creates duplicate orders from same message.
6. The bot cannot parse AI JSON reliably.
7. The bot cannot read Products sheet.
8. The bot cannot send Facebook reply.
9. The bot ignores image messages.
10. The bot replies in the wrong language style repeatedly.

---

# Troubleshooting Guide

## Problem: Bot gives wrong price

Check:

- Products sheet price/sale_price
- Product matching logic
- AI prompt includes product data
- OpenRouter response JSON selected_product

## Problem: Bot shows SKU

Check:

- AI_AGENT_SYSTEM_PROMPT hidden fields rule
- Facebook reply sends only reply_to_customer
- Product response template

## Problem: Bot creates order too early

Check:

- final confirmation rule
- required order fields
- should_create_order logic
- order summary step

## Problem: Bot does not understand image

Check:

- image_urls extracted from Facebook payload
- OpenRouter model supports vision
- image URL is accessible
- message builder includes image_url content
- OpenRouter request body uses content array

## Problem: Bot does not reply to Facebook

Check:

- Page access token
- Graph API version
- recipient PSID
- HTTP Request node response
- Facebook app mode/testing role

## Problem: Google Sheets not updating

Check:

- Google credentials
- spreadsheet ID
- tab names
- column names
- row mapping
- permission sharing

## Problem: AI JSON parse fails

Check:

- response_format json_object
- selected model quality
- system prompt says JSON only
- response-healing plugin if available
- parse node raw content path

---

# Notes for Codex

Codex must use this testing plan to build test fixtures, n8n manual trigger examples, and troubleshooting instructions.

Codex must not skip image testing.

Codex must not mark the project complete until both text and image tests pass.

Codex must assume the project owner is a beginner and provide exact step-by-step instructions.