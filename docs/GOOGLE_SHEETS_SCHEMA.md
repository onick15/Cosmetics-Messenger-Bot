# GOOGLE_SHEETS_SCHEMA.md

## Project: Facebook Messenger Cosmetics Auto-Reply Sales Agent

This project uses Google Sheets as the main database for product information, order management, conversation memory, settings, FAQs, and human handover requests.

The n8n workflow must use the exact tab names and column names defined in this document.

---

# Spreadsheet Tabs

The Google Spreadsheet must contain these 6 tabs:

1. Products
2. Orders
3. ConversationSessions
4. Settings
5. FAQ
6. HumanHandover

Tab names are case-sensitive and must match exactly.

---

# 1. Products Tab

The `Products` tab stores all product information.

## Columns

| Column Name | Required | Customer Visible | Description |
|---|---:|---:|---|
| product_id | Yes | No | Internal unique product ID, such as P001 |
| sku | Yes | No | Internal SKU. Never show to customer |
| product_name | Yes | Yes | Product name customer can see |
| brand_name | Yes | Yes | Brand name |
| category | Yes | Yes | Product category, such as Sunscreen, Facewash, Moisturizer |
| size | Yes | Yes | Product size, such as 50ml, 100ml, 60g |
| color | No | Yes, only if relevant | Product color or variation. Often empty for cosmetics |
| price | Yes | Yes | Regular price in BDT |
| sale_price | No | Yes, if available | Discount/sale price. Use this as active selling price if present |
| stock_quantity | Yes | No exact number | Internal stock amount |
| short_description | Yes | Yes | Short customer-friendly product description |
| full_description | No | Only if asked | Detailed description |
| ingredients | No | Only if asked | Ingredients or formula notes |
| how_to_use | No | Only if asked | Usage instruction |
| suitable_for | No | Yes, when relevant | Skin type or user type |
| skin_concern | No | Yes, when relevant | Acne, dark circle, melasma, sunscreen, etc. |
| image_url | No | Yes | Public product image URL |
| status | Yes | No | active, inactive, out_of_stock |
| tags | No | No | Search keywords for AI matching |
| notes_for_ai | No | No | Private instructions for AI. Never show to customer |

---

## Product Rules

The AI must follow these product rules:

1. Only sell products where `status` is `active`.
2. If `status` is `inactive`, do not recommend the product.
3. If `status` is `out_of_stock` or `stock_quantity` is 0, tell the customer the product is currently unavailable.
4. Do not show exact `stock_quantity` to the customer unless the Settings tab says `allow_exact_stock_count = yes`.
5. Never show `sku`, `product_id`, `tags`, or `notes_for_ai` to the customer.
6. If `sale_price` exists and is lower than `price`, use `sale_price` as the active selling price.
7. If `sale_price` is empty, use `price`.
8. If product size is available, mention it when discussing price.
9. If color is empty, do not ask customer for color.
10. If color is not empty, ask customer to choose a color before order confirmation.

---

## Cosmetics Safety Rules

Because the products are cosmetics/skincare items:

1. Do not claim that any product can cure, permanently fix, or medically treat a condition.
2. Do not say guaranteed result.
3. Use careful wording such as:
   - "may help"
   - "suitable for"
   - "commonly used for"
   - "result person to person vary korte pare"
4. For sensitive skin or allergy-related questions, suggest patch test first.
5. If customer describes a serious skin condition, recommend consulting a dermatologist.
6. Never provide medical diagnosis.

---

# 2. Orders Tab

The `Orders` tab stores confirmed customer orders.

## Columns

| Column Name | Required | Description |
|---|---:|---|
| order_id | Yes | Unique order ID |
| created_at | Yes | Order creation date and time |
| order_status | Yes | Pending, Confirmed, Cancelled, Delivered |
| facebook_user_id | Yes | Customer Facebook PSID/user ID |
| customer_facebook_name | No | Customer name from Facebook if available |
| customer_given_name | No | Name customer provides |
| phone | Yes | Customer phone number |
| full_address | Yes | Full delivery address |
| district | No | District |
| area | No | Area, thana, or local delivery area |
| delivery_zone | Yes | inside_dhaka or outside_dhaka |
| product_id | Yes | Product ID from Products tab |
| sku | Yes | Internal SKU from Products tab |
| product_name | Yes | Product name |
| brand_name | Yes | Brand |
| category | Yes | Product category |
| size | No | Product size |
| color | No | Product color if relevant |
| quantity | Yes | Quantity ordered |
| unit_price | Yes | Active selling price per unit |
| subtotal | Yes | unit_price × quantity |
| delivery_charge | Yes | Delivery charge |
| total_amount | Yes | subtotal + delivery_charge |
| payment_method | Yes | Cash on Delivery |
| customer_language | Yes | English, Bangla, Banglish, or Mixed |
| conversation_summary | No | Short summary of order conversation |
| admin_note | No | Internal admin note |
| last_customer_message | No | Final customer message before order |
| confirmation_text | Yes | Customer confirmation message |

---

## Order Creation Rules

An order must not be created unless all required information is available:

1. product_id
2. product_name
3. quantity
4. unit_price
5. customer phone number
6. full address
7. delivery zone
8. delivery charge
9. total amount
10. final customer confirmation

The AI must always ask for final confirmation before creating an order.

Example confirmation message:

"Confirm korchi:
Product: Qualyns High Protection Sunscreen
Quantity: 1
Total: ৳2,930
Payment: Cash on Delivery

Order confirm korbo?"

Only create order after the customer clearly confirms with messages like:

- yes
- confirm
- confirm koren
- হ্যাঁ
- কনফার্ম
- ঠিক আছে
- order den
- ok

---

## Order ID Format

Use this order ID format:

ORD-YYYYMMDD-HHMMSS

Example:

ORD-20260524-143012

---

# 3. ConversationSessions Tab

The `ConversationSessions` tab stores memory for each Facebook user.

## Columns

| Column Name | Required | Description |
|---|---:|---|
| facebook_user_id | Yes | Customer Facebook PSID/user ID |
| customer_facebook_name | No | Facebook name if available |
| detected_language | Yes | English, Bangla, Banglish, or Mixed |
| current_intent | Yes | product_inquiry, order_intent, faq, complaint, human_handover, unknown |
| interested_product_id | No | Product ID currently being discussed |
| interested_product_name | No | Product name currently being discussed |
| cart_json | No | JSON text containing selected product/order draft |
| missing_fields | No | Comma-separated list of missing order fields |
| last_customer_message | Yes | Latest customer message |
| last_ai_reply | No | Latest AI reply |
| order_stage | Yes | browsing, collecting_info, awaiting_confirmation, order_created, handover |
| updated_at | Yes | Last updated date/time |
| conversation_summary | No | Short running summary |

---

## Conversation Memory Rules

1. Use `facebook_user_id` as the unique session key.
2. If a customer sends a short message like "price koto?", use previous session context if available.
3. If previous product context is missing, ask which product they mean.
4. Keep `conversation_summary` short.
5. Update session after every customer message.
6. Clear or reset order-related fields after an order is created.
7. If the customer changes product, update interested product fields.

---

# 4. Settings Tab

The `Settings` tab stores business rules and configuration.

## Columns

| Column Name | Required | Description |
|---|---:|---|
| key | Yes | Setting name |
| value | Yes | Setting value |
| description | No | Explanation |

---

## Required Settings

The workflow must support these settings:

| key | Expected Value |
|---|---|
| business_name | Shop/page name |
| website_url | Public website or product listing URL |
| country | Bangladesh |
| payment_method | Cash on Delivery |
| inside_dhaka_delivery_charge | Number in BDT |
| outside_dhaka_delivery_charge | Number in BDT |
| default_currency | BDT |
| currency_symbol | ৳ |
| order_confirmation_required | yes |
| allow_exact_stock_count | yes or no |
| max_reply_length | short |
| human_handover_keywords | Comma-separated keywords |
| unavailable_reply | Default out-of-stock reply |
| medical_disclaimer | Cosmetics safety disclaimer |
| delivery_time_inside_dhaka | Example: 1-2 working days |
| delivery_time_outside_dhaka | Example: 2-5 working days |
| return_policy | Simple return/exchange policy |
| authenticity_message | Product authenticity reply |
| default_reply_when_unclear | Fallback reply |

---

## Settings Rules

1. The AI must use delivery charges from Settings, not hardcoded values.
2. The AI must use `payment_method` from Settings.
3. The AI must use `currency_symbol` when showing prices.
4. If `allow_exact_stock_count = no`, never reveal exact stock count.
5. If customer uses a human handover keyword, create a HumanHandover row and stop automated sales flow.
6. If customer asks a FAQ-type question, use the FAQ tab first.
7. If customer asks broadly what products are available, reply with product categories only and refer to `website_url` for the full list.

---

# 5. FAQ Tab

The `FAQ` tab stores reusable answers.

## Columns

| Column Name | Required | Description |
|---|---:|---|
| faq_id | Yes | Unique FAQ ID |
| question_keywords | Yes | Comma-separated search keywords |
| answer_english | Yes | English answer |
| answer_bangla | Yes | Bangla answer |
| answer_banglish | Yes | Banglish answer |
| status | Yes | active or inactive |

---

## FAQ Rules

1. Only use FAQs where `status = active`.
2. Match customer question against `question_keywords`.
3. Reply using the language style of the customer:
   - English customer → `answer_english`
   - Bangla customer → `answer_bangla`
   - Banglish customer → `answer_banglish`
   - Mixed customer → use a natural mixed style
4. Keep FAQ replies short.
5. If FAQ answer is not enough, continue the sales conversation naturally.

---

# 6. HumanHandover Tab

The `HumanHandover` tab stores cases where an admin should reply manually.

## Columns

| Column Name | Required | Description |
|---|---:|---|
| handover_id | Yes | Unique handover ID |
| created_at | Yes | Date/time |
| facebook_user_id | Yes | Customer Facebook PSID/user ID |
| customer_name | No | Customer name |
| reason | Yes | human_requested, complaint, angry_customer, unclear_product, ai_uncertain |
| last_message | Yes | Customer's latest message |
| ai_summary | Yes | Short summary for admin |
| status | Yes | open, resolved |
| admin_note | No | Internal note |

---

## Handover Rules

Create a human handover when:

1. Customer asks for admin/human/call.
2. Customer is angry or complains strongly.
3. Customer asks for medical advice beyond product information.
4. Customer asks something the AI cannot answer from available data.
5. Customer reports wrong product, damaged product, refund, or exchange.
6. AI confidence is low after trying to clarify.

When handover is created, the AI should reply politely:

English:
"Thanks. I’m forwarding this to our admin team. They will reply as soon as possible."

Bangla:
"ধন্যবাদ। বিষয়টি আমাদের অ্যাডমিন টিমকে জানাচ্ছি। তারা যত দ্রুত সম্ভব রিপ্লাই করবেন।"

Banglish:
"Thanks. Ei issue ta admin team ke forward korchi. Tara as soon as possible reply korbe."

---

# Language Rules

The AI must match the customer's language style.

## Language Detection

Classify customer language as:

1. English
2. Bangla
3. Banglish
4. Mixed

## Reply Style

| Customer Style | AI Reply Style |
|---|---|
| English | English |
| Bangla | Bangla |
| Banglish | Banglish |
| Mixed | Mixed Bangla-English style |

Do not over-formalize the reply. The assistant should sound like a polite Bangladeshi cosmetics page seller.

---

# Price and Total Calculation Rules

Active unit price:

1. If `sale_price` is available and lower than `price`, use `sale_price`.
2. Otherwise use `price`.

Subtotal:

quantity × active unit price

Delivery charge:

1. If delivery zone is inside Dhaka, use `inside_dhaka_delivery_charge`.
2. If delivery zone is outside Dhaka, use `outside_dhaka_delivery_charge`.
3. If delivery zone is unknown, ask customer location/address before final total.

Total amount:

subtotal + delivery_charge

---

# Customer Data Rules

1. Ask for phone number only when customer is ordering.
2. Ask for address only when customer is ordering.
3. Do not ask for unnecessary personal data.
4. Do not expose internal IDs or SKU to customer.
5. Store phone/address only in Orders and ConversationSessions when needed.

---

# Product Matching Rules

The AI should match products using:

1. product_name
2. brand_name
3. category
4. size
5. skin_concern
6. suitable_for
7. tags
8. previous conversation context

Examples:

| Customer Message | Matching Logic |
|---|---|
| sunscreen ache? | category or tags include sunscreen |
| oily skin er jonno ki ache? | suitable_for or tags include oily skin |
| acne er product ache? | skin_concern or category includes acne |
| Qualyns price? | brand_name/product_name contains Qualyns |
| facewash koto? | category contains Facewash |

If multiple products match, ask a clarification question and show 2-4 options.

---

# Reply Visibility Rules

Never show these fields to customer:

1. product_id
2. sku
3. stock_quantity exact number, unless allowed
4. tags
5. notes_for_ai
6. admin_note
7. internal session data
8. internal order logic

Only show customer-friendly product and order information.

---

# Minimum Required Working Behavior

The n8n workflow and AI agent must be able to:

1. Receive Facebook customer messages.
2. Read Products sheet.
3. Read Settings sheet.
4. Read FAQ sheet.
5. Read or update ConversationSessions.
6. Understand English, Bangla, Banglish, and mixed messages.
7. Answer product questions using Products data.
8. Answer FAQ questions using FAQ data.
9. Ask missing order details.
10. Confirm order summary.
11. Create order in Orders sheet only after final confirmation.
12. Create HumanHandover row when needed.
13. Reply back to customer through Facebook Messenger.

---

# Important Implementation Note

The AI should return structured JSON to n8n.

The customer-facing reply should be stored in a field called:

reply_to_customer

n8n should send only `reply_to_customer` to Facebook Messenger.

The AI must not send raw JSON directly to the customer.
