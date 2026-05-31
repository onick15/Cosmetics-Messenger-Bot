# N8N_WORKFLOW_PLAN.md

## Project

Facebook Messenger cosmetics auto-reply sales agent using:

- n8n cloud
- Facebook Page / Messenger
- OpenRouter LLM
- Google Sheets database
- Cash on Delivery order management

The user is a beginner and should not be expected to manually edit code. All generated code, expressions, prompts, and mapping logic must be complete and copy-paste ready.

---

# Main Goal

Build an n8n automation that receives customer messages from a Facebook Page, uses an AI sales agent to understand and reply naturally, reads product/FAQ/settings data from Google Sheets, remembers conversation state, and creates confirmed orders in the Orders sheet.

---

# Data Sources

The automation uses one Google Spreadsheet with these exact tabs:

1. Products
2. Orders
3. ConversationSessions
4. Settings
5. FAQ
6. HumanHandover

The schema is defined in:

docs/GOOGLE_SHEETS_SCHEMA.md

The AI behavior is defined in:

docs/AI_AGENT_SYSTEM_PROMPT.md

---

# Recommended Workflow Design

Create 3 n8n workflows:

1. FB_Messenger_Inbound_Main
2. AI_Sales_Agent_Processor
3. Order_And_Handover_Handler

This separation makes the project easier to debug.

If n8n cloud plan or beginner setup makes multiple workflows difficult, create one workflow first and organize it with sticky notes.

---

# Workflow 1: FB_Messenger_Inbound_Main

## Purpose

Receive incoming Facebook Page messages and pass clean customer message data to the AI processing workflow.

## Trigger Options

Preferred:

- Facebook Trigger node, if available and working

Alternative:

- Webhook node connected to Meta Messenger webhook

## Required Incoming Data

Extract these fields:

- facebook_user_id
- customer_message
- customer_facebook_name, if available
- message_id
- page_id
- timestamp

## Ignore Non-Text Events Initially

For version 1, ignore:

- delivery receipts
- read receipts
- postbacks
- reactions
- attachments
- stickers
- images
- audio
- video

If message text is empty, reply or ignore safely.

Recommended customer reply for unsupported message:

Banglish:

"Sorry, ami ekhono only text message handle korte parchi. Product name likhe pathale help korte parbo."

Bangla:

"দুঃখিত, আমি এখন শুধু টেক্সট মেসেজ বুঝতে পারছি। প্রোডাক্টের নাম লিখে পাঠালে সাহায্য করতে পারবো।"

English:

"Sorry, I can currently handle text messages only. Please type the product name and I can help."

---

# Workflow 1 Node Plan

## Node 1: Facebook Trigger or Webhook

Receives Messenger events.

Output should include raw Facebook event data.

## Node 2: Normalize Facebook Message

Use Set node or Code node.

Create clean fields:

- facebook_user_id
- customer_message
- customer_facebook_name
- message_id
- page_id
- event_timestamp
- current_datetime

Expected normalized JSON:

{
  "facebook_user_id": "",
  "customer_message": "",
  "customer_facebook_name": "",
  "message_id": "",
  "page_id": "",
  "event_timestamp": "",
  "current_datetime": ""
}

## Node 3: Basic Validation

Use IF node.

If customer_message is empty:

- Stop workflow, or send unsupported message reply

If customer_message exists:

- Continue to processor

## Node 4: Execute AI_Sales_Agent_Processor

Call Workflow 2 using Execute Workflow node.

Pass normalized message data.

## Node 5: Send Facebook Reply

Send the final reply to the Facebook user.

Use the `reply_to_customer` returned from Workflow 2 or Workflow 3.

---

# Workflow 2: AI_Sales_Agent_Processor

## Purpose

Prepare all database context, call OpenRouter AI, parse JSON output, update session, and pass order/handover decisions to Workflow 3.

---

# Workflow 2 Node Plan

## Node 1: Start From Execute Workflow

Receives:

- facebook_user_id
- customer_message
- customer_facebook_name
- message_id
- page_id
- current_datetime

## Node 2: Read Products Sheet

Google Sheets node:

- Operation: Read
- Sheet: Products
- Return all rows

Filter in n8n or prompt:

Only active products should be used for selling.

However, include out_of_stock rows if needed so AI can answer availability.

## Node 3: Read Settings Sheet

Google Sheets node:

- Operation: Read
- Sheet: Settings
- Return all rows

Transform key-value rows into one settings object.

Example:

{
  "business_name": "Your Shop Name",
  "payment_method": "Cash on Delivery",
  "inside_dhaka_delivery_charge": "80",
  "outside_dhaka_delivery_charge": "130"
}

## Node 4: Read FAQ Sheet

Google Sheets node:

- Operation: Read
- Sheet: FAQ
- Return active rows only if possible

## Node 5: Lookup Conversation Session

Google Sheets node:

- Operation: Lookup
- Sheet: ConversationSessions
- Lookup column: facebook_user_id
- Lookup value: incoming facebook_user_id

If no session exists, continue with empty session object.

## Node 6: Build AI Input Object

Use Set node or Code node.

Create one object:

{
  "customer_message": "",
  "facebook_user_id": "",
  "customer_facebook_name": "",
  "current_datetime": "",
  "products": [],
  "settings": {},
  "faq": [],
  "conversation_session": {}
}

## Node 7: OpenRouter Chat Completion

Use HTTP Request node or OpenAI-compatible node.

Recommended model for initial build:

- free model for testing from OpenRouter
- later use GPT-5.5 or GPT-5.5-mini equivalent if available through your provider

Important:

The AI system prompt must come from:

docs/AI_AGENT_SYSTEM_PROMPT.md

In n8n, paste the contents of that file into the system/developer message field.

User message should be the AI input object as JSON.

Recommended model settings:

- temperature: 0.2 to 0.4
- response format: JSON object if supported
- max tokens: enough for JSON output
- timeout: 30 to 60 seconds

## Node 8: Parse AI JSON

Use Code node.

Parse the model output into JSON.

If JSON parsing fails:

- create safe fallback reply
- do not create order
- create internal error note

Fallback Banglish reply:

"Sorry, ami ekhon reply korte ektu problem face korchi. Admin team shortly check korbe."

Also create a HumanHandover row if possible.

## Node 9: Validate AI Output

Use IF or Code node.

Check:

- reply_to_customer exists
- should_create_order is boolean
- should_create_handover is boolean
- order_draft exists
- session_update exists

If validation fails, use fallback reply and do not create order.

## Node 10: Update or Create Conversation Session

Google Sheets node:

If existing session found:

- Update row in ConversationSessions

If no session found:

- Append row in ConversationSessions

Use AI `session_update` fields plus latest customer message and latest AI reply.

## Node 11: Execute Order_And_Handover_Handler

Pass AI JSON plus incoming message data.

Workflow 3 will:

- create order if needed
- create handover if needed
- return final customer reply

---

# Workflow 3: Order_And_Handover_Handler

## Purpose

Create confirmed order rows and human handover rows based on AI output.

---

# Workflow 3 Node Plan

## Node 1: Start From Execute Workflow

Receives:

- incoming message data
- parsed AI JSON

## Node 2: IF should_create_order = true

If true:

- Validate required order fields
- Create order row in Orders sheet
- Return final order confirmation reply

If false:

- Continue to handover check

## Node 3: Validate Required Order Fields

Required:

- product_id
- sku
- product_name
- quantity
- unit_price
- subtotal
- delivery_charge
- total_amount
- phone
- full_address
- payment_method
- confirmation_text or last_customer_message

If required fields are missing:

- Do not create order
- Reply asking for missing info
- Update session if needed

## Node 4: Generate Order ID

Use Code node.

Format:

ORD-YYYYMMDD-HHMMSS

Example:

ORD-20260524-143012

## Node 5: Append Order Row

Google Sheets node:

- Operation: Append
- Sheet: Orders

Map fields exactly according to docs/GOOGLE_SHEETS_SCHEMA.md.

Set:

- order_status: Pending
- payment_method: Cash on Delivery
- created_at: current_datetime
- confirmation_text: latest customer confirmation message

## Node 6: Final Order Reply

Replace or use AI reply with order ID.

Language should match AI `detected_language`.

English:

"Thank you! Your order is confirmed. Order ID: {{order_id}}. Our team will update you about delivery."

Bangla:

"ধন্যবাদ! আপনার অর্ডার কনফার্ম হয়েছে। Order ID: {{order_id}}। ডেলিভারি আপডেট আমাদের টিম জানাবে।"

Banglish:

"Thank you! Apnar order confirm hoyeche. Order ID: {{order_id}}. Delivery update amader team janabe."

## Node 7: IF should_create_handover = true

If true:

- Create HumanHandover row
- Return AI reply_to_customer

If false:

- Return AI reply_to_customer

## Node 8: Generate Handover ID

Use Code node.

Format:

HO-YYYYMMDD-HHMMSS

Example:

HO-20260524-143012

## Node 9: Append HumanHandover Row

Google Sheets node:

- Operation: Append
- Sheet: HumanHandover

Map:

- handover_id
- created_at
- facebook_user_id
- customer_name
- reason
- last_message
- ai_summary
- status = open
- admin_note

---

# Facebook Reply Sending

The final message sent to Facebook must always be plain text.

Send only:

reply_to_customer

Never send:

- full AI JSON
- internal_note
- order_draft
- session_update
- product_id
- sku

---

# Recommended n8n Error Handling

Add error handling for:

1. Google Sheets read failure
2. OpenRouter API failure
3. AI invalid JSON
4. Facebook reply failure
5. Order append failure
6. Session update failure

For customer-facing failures, use a polite fallback message.

Banglish:

"Sorry, ekhon ektu technical problem hocche. Admin team shortly check korbe."

Bangla:

"দুঃখিত, এখন একটু টেকনিক্যাল সমস্যা হচ্ছে। অ্যাডমিন টিম দ্রুত দেখে নেবে।"

English:

"Sorry, we are facing a small technical issue. Our admin team will check shortly."

---

# OpenRouter Setup Notes

OpenRouter should be called through an HTTP Request node if n8n does not have a direct compatible node.

Common HTTP setup:

- Method: POST
- URL: https://openrouter.ai/api/v1/chat/completions
- Authentication: Header Auth
- Header: Authorization: Bearer YOUR_OPENROUTER_API_KEY
- Header: Content-Type: application/json

Recommended body structure:

{
  "model": "OPENROUTER_MODEL_ID",
  "messages": [
    {
      "role": "system",
      "content": "PASTE AI_AGENT_SYSTEM_PROMPT HERE"
    },
    {
      "role": "user",
      "content": "PASTE JSON STRING OF AI INPUT OBJECT HERE"
    }
  ],
  "temperature": 0.3
}

The exact model ID should be configured in n8n credentials or environment/settings.

---

# Google Sheets Mapping: Orders

Map `order_draft` and generated values to Orders columns:

- order_id: generated order ID
- created_at: current datetime
- order_status: Pending
- facebook_user_id: incoming facebook_user_id
- customer_facebook_name: incoming customer_facebook_name
- customer_given_name: order_draft.customer_given_name
- phone: order_draft.phone
- full_address: order_draft.full_address
- district: order_draft.district
- area: order_draft.area
- delivery_zone: order_draft.delivery_zone
- product_id: order_draft.product_id
- sku: order_draft.sku
- product_name: order_draft.product_name
- brand_name: order_draft.brand_name
- category: order_draft.category
- size: order_draft.size
- color: order_draft.color
- quantity: order_draft.quantity
- unit_price: order_draft.unit_price
- subtotal: order_draft.subtotal
- delivery_charge: order_draft.delivery_charge
- total_amount: order_draft.total_amount
- payment_method: order_draft.payment_method
- customer_language: ai.detected_language
- conversation_summary: ai.session_update.conversation_summary
- admin_note: ai.internal_note
- last_customer_message: incoming customer_message
- confirmation_text: incoming customer_message

---

# Google Sheets Mapping: ConversationSessions

Map AI/session values to ConversationSessions columns:

- facebook_user_id: incoming facebook_user_id
- customer_facebook_name: incoming customer_facebook_name
- detected_language: ai.detected_language
- current_intent: ai.session_update.current_intent
- interested_product_id: ai.session_update.interested_product_id
- interested_product_name: ai.session_update.interested_product_name
- cart_json: ai.session_update.cart_json
- missing_fields: ai.session_update.missing_fields
- last_customer_message: incoming customer_message
- last_ai_reply: ai.reply_to_customer
- order_stage: ai.order_stage
- updated_at: current datetime
- conversation_summary: ai.session_update.conversation_summary

---

# Google Sheets Mapping: HumanHandover

Map values to HumanHandover columns:

- handover_id: generated handover ID
- created_at: current datetime
- facebook_user_id: incoming facebook_user_id
- customer_name: incoming customer_facebook_name
- reason: ai.handover_reason
- last_message: incoming customer_message
- ai_summary: ai.session_update.conversation_summary or ai.internal_note
- status: open
- admin_note: ai.internal_note

---

# Testing Mode

Before connecting to real Facebook Messenger, create a manual testing workflow.

Use a Manual Trigger with test fields:

{
  "facebook_user_id": "TEST_USER_001",
  "customer_facebook_name": "Test Customer",
  "customer_message": "Qualyns sunscreen price koto?",
  "current_datetime": "2026-05-24 12:00:00"
}

Run the AI workflow and check:

- product matching
- language detection
- reply quality
- JSON parsing
- session update
- order creation logic

---

# Version 1 Scope

Version 1 must support:

1. Text messages only
2. Product price question
3. Product availability question
4. Product description question
5. FAQ answers
6. Single-product order flow
7. Cash on Delivery only
8. Bangladesh delivery only
9. Conversation memory
10. Human handover
11. Google Sheets order creation

Do not build these in Version 1:

- Multi-product cart
- Online payment
- Image recognition
- Voice/audio message handling
- Automatic inventory deduction
- Admin dashboard
- Return/refund automation
- Product recommendation engine beyond simple matching

---

# Beginner-Friendly Build Requirement

Codex must produce instructions and files assuming the project owner is a full beginner.

The project owner should not be expected to:

- write code manually
- debug complex JavaScript
- understand API internals
- edit generated code

Codex should provide:

- copy-paste-ready n8n Code node snippets
- exact Google Sheets mappings
- exact OpenRouter HTTP body
- exact test messages
- troubleshooting instructions
- clear step-by-step build order