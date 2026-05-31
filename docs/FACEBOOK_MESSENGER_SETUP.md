# FACEBOOK_MESSENGER_SETUP.md

## Purpose

This file explains how Facebook Messenger should connect with n8n for the cosmetics auto-reply sales agent.

The project owner is a beginner, so Codex must provide complete step-by-step instructions, placeholders, and copy-paste-ready n8n setup guidance.

---

# Project Context

Customers will message a Facebook Page.

n8n will receive the message, process it with the AI sales agent, read/write Google Sheets data, and send a reply back to the same Facebook Messenger conversation.

Main flow:

Facebook Page Messenger → n8n → OpenRouter AI → Google Sheets → n8n → Facebook Messenger reply

---

# Basic Requirement

Version 1 must support:

1. Text messages
2. Image messages
3. Text + image messages

Customers may send:

- Product name by text
- Product screenshot
- Product photo
- Product image with text like "eta price koto?"
- Product image only

The AI should use the image to help understand which product the customer is asking about.

---

# Important Meta/Facebook Notes

Facebook Messenger setup normally requires:

1. A Facebook Page
2. A Meta Developer account
3. A Meta App
4. Messenger product added to the Meta App
5. Webhook callback URL
6. Verify token
7. Page access token
8. Page subscription to messaging events
9. Required permissions depending on app mode and use case

Meta webhook verification sends a verification request to the callback URL and expects the app/n8n endpoint to check the `hub.verify_token` value and return the `hub.challenge` value when the token matches.

The Messenger Send API uses a Page access token to send replies from the Page to the Messenger user.

---

# Recommended Beginner Setup

Use one of these two methods.

## Option A: n8n Facebook Trigger Node

Use this if the n8n Facebook Trigger works correctly with the user’s Facebook App.

Pros:

- Easier setup inside n8n
- Less custom webhook handling
- Built-in trigger node

Cons:

- May be confusing with Meta app credentials
- May not expose all Messenger event details
- Some users report setup difficulty

## Option B: n8n Webhook Node + Facebook Send API

Use this if Facebook Trigger is difficult or unreliable.

Pros:

- More transparent
- Easier to debug raw Facebook webhook data
- Works closer to Meta’s official Messenger webhook structure
- Better for handling text and image attachments

Cons:

- Requires webhook verification handling
- Requires HTTP Request node to send replies

## Recommendation

For this project, Codex should support both options, but build Version 1 using:

Option B: n8n Webhook Node + Facebook Send API

Reason:

The project needs clear control over incoming message payloads, image attachments, and outgoing replies.

---

# Required Secret Values

The project owner must prepare these values.

Do not hardcode secrets in public files.

Use n8n credentials, environment variables, or private n8n workflow variables.

## Required Values

- META_APP_ID
- META_APP_SECRET
- FACEBOOK_PAGE_ID
- FACEBOOK_PAGE_ACCESS_TOKEN
- FACEBOOK_VERIFY_TOKEN
- N8N_WEBHOOK_URL
- FACEBOOK_GRAPH_API_VERSION

## Example Placeholders

META_APP_ID=your-meta-app-id

META_APP_SECRET=your-meta-app-secret

FACEBOOK_PAGE_ID=your-facebook-page-id

FACEBOOK_PAGE_ACCESS_TOKEN=your-page-access-token

FACEBOOK_VERIFY_TOKEN=choose-a-random-secret-string

N8N_WEBHOOK_URL=https://your-n8n-domain/webhook/facebook-messenger

FACEBOOK_GRAPH_API_VERSION=v19.0

---

# Facebook Page Requirements

The project owner already has a Facebook Page for testing.

The Page should be connected to the Meta App Messenger product.

The Page must be subscribed to Messenger webhook events.

For Version 1, support text and image messages.

---

# Meta App Setup Checklist

Codex should give beginner-friendly steps for the user to do manually inside Meta Developer dashboard.

## Step 1: Create or Open Meta App

1. Go to Meta for Developers.
2. Open existing app or create a new app.
3. Choose a business or app type suitable for Messenger.
4. Add the Messenger product.

## Step 2: Connect Facebook Page

1. In the Messenger product settings, connect the test Facebook Page.
2. Generate or select a Page access token.
3. Store the Page access token safely in n8n.

## Step 3: Configure Webhooks

1. Add Webhooks product if needed.
2. Choose Page object for subscription.
3. Add n8n webhook callback URL.
4. Add the verify token.
5. Subscribe to messaging-related events.

For Version 1, subscribe to:

- messages
- messaging_postbacks if postbacks are later needed

For now, `messages` is the main required event.

## Step 4: Test Webhook Verification

Meta will send a GET verification request to the n8n webhook URL.

The webhook must return `hub.challenge` only if `hub.verify_token` matches the configured verify token.

## Step 5: Test Incoming Message

Send a text message to the Facebook Page as a tester.

Then send an image message to the Facebook Page as a tester.

n8n should receive both webhook events.

---

# n8n Workflow: Webhook Verification

Meta sends a GET request for webhook verification.

The n8n workflow must support GET verification.

## Expected Query Parameters

Meta may send:

- hub.mode
- hub.verify_token
- hub.challenge

## Verification Logic

If:

hub.verify_token equals FACEBOOK_VERIFY_TOKEN

Then return:

hub.challenge

Otherwise return HTTP 403 or a clear failure response.

---

# n8n Webhook Node Setup

Create a Webhook node.

## Webhook Node Settings

HTTP Method:

GET and POST support may require separate webhook nodes or separate workflows.

Recommended:

1. One GET webhook for verification
2. One POST webhook for receiving messages

Path:

facebook-messenger

Response Mode:

Respond immediately or respond with last node depending on n8n setup.

For verification GET, response must return the challenge text.

For POST message events, response should return quickly with success.

---

# GET Verification Workflow

Workflow name:

FB_Messenger_Webhook_Verification

## Node 1: Webhook

Method:

GET

Path:

facebook-messenger

## Node 2: Check Verify Token

Use IF node or Code node.

Logic:

- Read query parameter `hub.verify_token`
- Compare with configured FACEBOOK_VERIFY_TOKEN
- If matched, return `hub.challenge`
- If not matched, return 403

## Example Code Node for Verification

Codex should produce a working n8n Code node similar to:

```javascript
const query = $json.query || {};
const verifyToken = "PASTE_YOUR_VERIFY_TOKEN_HERE_OR_USE_N8N_VARIABLE";

if (query["hub.verify_token"] === verifyToken) {
  return [
    {
      json: {
        statusCode: 200,
        body: query["hub.challenge"] || ""
      }
    }
  ];
}

return [
  {
    json: {
      statusCode: 403,
      body: "Verification failed"
    }
  }
];
```

Codex should adapt this to the exact n8n response method used.

---

# POST Message Workflow

Workflow name:

FB_Messenger_Inbound_Main

## Node 1: Webhook

Method:

POST

Path:

facebook-messenger

This receives Messenger events.

## Node 2: Respond to Facebook Quickly

Facebook expects webhook endpoints to respond quickly.

The workflow should acknowledge the webhook event as soon as possible, then process the message.

If using n8n response mode with long AI processing, Codex should ensure the webhook does not timeout.

Recommended approach:

1. Receive webhook.
2. Return success response quickly.
3. Continue processing through workflow if n8n supports it, or use a separate execution path.

If that is too complex for Version 1, keep AI processing fast and return 200 OK after the flow.

## Node 3: Extract Messenger Event

Facebook Messenger webhook event usually contains nested entries and messaging events.

Codex must create a Code node that extracts:

- facebook_user_id
- page_id
- message_id
- customer_message
- message_type
- image_urls
- timestamp
- raw_event

Important:

The customer sender ID is normally the PSID from the Messenger event sender.

---

# Supported Message Types in Version 1

Version 1 must support:

1. Text messages
2. Image messages
3. Text + image messages together if Facebook sends both

Version 1 can still ignore or politely handle:

- stickers
- voice/audio
- video
- files
- reactions
- delivery receipts
- read receipts

---

# Image Message Handling

Customers may send product screenshots or product photos.

The system should use image understanding for:

1. Reading product names from screenshots
2. Understanding which product the customer is asking about
3. Matching image content with product data when possible
4. Answering product availability/price questions after matching
5. Asking clarification if image is unclear

The AI must not guess product details only from the image.

If the image appears to show a product, the AI should use the image to help identify the product, then confirm against the Products sheet.

Example customer sends product image and says:

"eta price koto?"

The AI should:

1. Inspect the image using a vision-capable model
2. Try to identify visible product name, brand, size, or label text
3. Match that information against Products sheet
4. Reply with price only if a matching product exists in Products sheet
5. Ask clarification if no confident match exists

---

# Image Safety Rules

The AI must follow these rules for images:

1. Do not identify real people in images.
2. Do not make medical diagnosis from skin/face images.
3. If customer sends a face/skin problem image, do not diagnose.
4. For skin concern images, suggest general product guidance only if product data supports it.
5. For serious skin issues, irritation, allergy, burning, rash, pregnancy-related skincare, or medical condition, create human handover or suggest dermatologist.
6. Never claim guaranteed skincare results from an image.
7. Never create an order based only on an image without customer confirmation.
8. Never guess exact product price from image only.
9. Always verify product details against Products sheet before giving price or availability.

Example Banglish reply for skin issue image:

"Image dekhe exact skin condition diagnose kora possible na. Sensitive/irritation thakle dermatologist er suggestion neya better. Apni chaile ami available skincare products er general info dite pari."

---

# Messenger Image Attachment Extraction

Facebook Messenger image messages usually come as message attachments.

Codex must extract:

- attachment_type
- image_url if available
- customer_message text if available
- facebook_user_id
- message_id
- page_id
- timestamp

Expected normalized output should include:

```json
{
  "facebook_user_id": "",
  "page_id": "",
  "message_id": "",
  "customer_message": "",
  "message_type": "text | image | text_and_image",
  "image_urls": [],
  "customer_facebook_name": "",
  "event_timestamp": "",
  "current_datetime": "",
  "raw_event": {}
}
```

---

# Example Code Node: Normalize Messenger Text and Image Message

Codex should create a Code node similar to this:

```javascript
const body = $json.body || $json;
const entries = body.entry || [];
const output = [];

for (const entry of entries) {
  const messagingEvents = entry.messaging || [];

  for (const event of messagingEvents) {
    const senderId = event.sender?.id || "";
    const pageId = event.recipient?.id || entry.id || "";
    const messageText = event.message?.text || "";
    const messageId = event.message?.mid || "";
    const timestamp = event.timestamp || Date.now();

    const attachments = event.message?.attachments || [];
    const imageUrls = [];

    for (const attachment of attachments) {
      if (attachment.type === "image") {
        const imageUrl = attachment.payload?.url || "";
        if (imageUrl) {
          imageUrls.push(imageUrl);
        }
      }
    }

    if (!senderId) {
      continue;
    }

    if (!messageText && imageUrls.length === 0) {
      continue;
    }

    let messageType = "text";
    if (messageText && imageUrls.length > 0) {
      messageType = "text_and_image";
    } else if (!messageText && imageUrls.length > 0) {
      messageType = "image";
    }

    output.push({
      json: {
        facebook_user_id: senderId,
        page_id: pageId,
        message_id: messageId,
        customer_message: messageText,
        message_type: messageType,
        image_urls: imageUrls,
        customer_facebook_name: "",
        event_timestamp: timestamp,
        current_datetime: new Date().toISOString(),
        raw_event: event
      }
    });
  }
}

return output;
```

---

# Unsupported Message Fallback

If incoming event has no text and no image, do not call AI.

Optional fallback reply:

Banglish:

"Sorry, ami ekhono text and image message handle korte parchi. Product name likhe ba image pathale help korte parbo."

Bangla:

"দুঃখিত, আমি এখন টেক্সট ও ইমেজ মেসেজ বুঝতে পারছি। প্রোডাক্টের নাম লিখে বা ছবি পাঠালে সাহায্য করতে পারবো।"

English:

"Sorry, I can currently handle text and image messages. Please type the product name or send a product image and I can help."

---

# Send Facebook Messenger Reply

Use HTTP Request node to send replies through Facebook Send API.

## Method

POST

## URL

https://graph.facebook.com/{{FACEBOOK_GRAPH_API_VERSION}}/me/messages?access_token={{FACEBOOK_PAGE_ACCESS_TOKEN}}

Codex should allow the Graph API version to be changed easily.

Use a variable:

FACEBOOK_GRAPH_API_VERSION

Example:

v19.0

## Headers

Content-Type: application/json

## Body

```json
{
  "recipient": {
    "id": "{{facebook_user_id}}"
  },
  "message": {
    "text": "{{reply_to_customer}}"
  },
  "messaging_type": "RESPONSE"
}
```

## Important

Only send:

reply_to_customer

Never send:

- AI JSON
- order_draft
- SKU
- internal_note
- session_update
- raw_event
- customer private data unless needed for order confirmation

---

# Example HTTP Request Body for Reply

Codex should generate this n8n body mapping:

```json
{
  "recipient": {
    "id": "={{ $json.facebook_user_id }}"
  },
  "message": {
    "text": "={{ $json.reply_to_customer }}"
  },
  "messaging_type": "RESPONSE"
}
```

Depending on n8n node placement, Codex should adjust expressions to the actual item structure.

---

# Sending Image Replies Later

Version 1 can understand incoming customer images.

Version 1 does not need to send product images back automatically unless Codex can implement it safely.

For first working version, reply with text only.

Later improvement:

If product image_url exists in Products sheet, n8n may send an image attachment reply using Facebook Send API.

The bot can say:

Banglish:

"Ji, ei product er image available ache. Details bolchi."

Bangla:

"জি, এই প্রোডাক্টের ছবি আছে। বিস্তারিত বলছি।"

English:

"Yes, this product image is available. Here are the details."

---

# Customer Profile Name

Version 1 can leave `customer_facebook_name` empty.

Later improvement:

Use Facebook Graph API to fetch customer profile information if permissions allow it.

Do not block Version 1 on customer profile name.

---

# App Mode and Testing Notes

For testing, the Meta app may be in Development mode.

In Development mode, only users with app roles such as admin, developer, or tester may be able to interact fully.

Before public use, app review and required permissions may be needed.

Codex should clearly explain this to the user during implementation.

---

# Permissions Notes

Required permissions can depend on the exact Messenger setup, app mode, and Meta policies.

Codex should not guess final production permissions blindly.

For testing with the user’s own Page and app roles, start with the available Messenger setup in Meta Developer dashboard.

For production/public use, the user may need Meta App Review for Messenger-related permissions.

---

# Duplicate Message Protection

Facebook may retry webhook delivery.

Codex should add duplicate protection using `message_id`.

Recommended approach:

1. Store processed message IDs in ConversationSessions if simple.
2. Or create a separate ProcessedMessages sheet later.

For Version 1, Codex should at least check if `message_id` exists and design the workflow so repeated events do not create duplicate orders.

Important:

Never create duplicate orders from the same confirmation message.

---

# Recommended Extra Sheet for Later

Optional future tab:

ProcessedMessages

Columns:

- message_id
- facebook_user_id
- processed_at
- action_taken

Do not require this for Version 1 unless duplicate order testing shows a problem.

---

# Error Handling for Facebook Reply

If sending reply fails:

1. Do not retry infinitely.
2. Log the error in n8n execution.
3. Optionally create HumanHandover row.
4. Do not create another order because of reply failure.

---

# Facebook 24-Hour Messaging Window

Messenger replies are generally expected to follow Meta’s messaging rules and policies.

For this Version 1 sales assistant, reply only to customer-initiated messages.

Do not send promotional outbound messages to users who have not recently messaged the Page.

---

# Privacy and Customer Data Rules

The workflow will collect customer phone number and address only when the customer wants to order.

Rules:

1. Do not ask for phone/address unless order intent exists.
2. Store phone/address only in Orders and session memory as needed.
3. Do not send customer phone/address to unnecessary services.
4. Never expose customer information in public logs.
5. Do not send raw customer data to any extra third-party tool beyond the required AI provider and database.
6. Customer images should only be used for product identification or general skincare product guidance.
7. Do not store customer images unless the user explicitly designs that later.
8. Do not use customer face/skin images for diagnosis.

---

# Beginner Test Plan

Before using real customer messages, test in this order:

1. Verify Meta webhook GET challenge works.
2. Send a simple text message to the Page:
   "hello"
3. Confirm n8n receives the POST payload.
4. Confirm n8n extracts `facebook_user_id`.
5. Confirm n8n extracts `customer_message`.
6. Send a product image to the Page.
7. Confirm n8n extracts `image_urls`.
8. Confirm n8n sets `message_type` as `image` or `text_and_image`.
9. Confirm OpenRouter vision-capable model receives image data.
10. Confirm OpenRouter returns valid JSON.
11. Confirm Google Sheets session updates.
12. Confirm Facebook reply is sent.
13. Test product price by text:
   "Qualyns sunscreen price koto?"
14. Test product price by image:
   Send product image with message "eta price koto?"
15. Test order flow:
   "1 ta nibo"
16. Test address and phone collection.
17. Test final confirmation:
   "confirm koren"
18. Confirm order row appears in Orders sheet.
19. Confirm no SKU is shown to customer.
20. Confirm no order is created from image only without confirmation.

---

# Version 1 Limitations

Version 1 supports:

- text messages
- image messages
- text + image messages
- customer product screenshots/photos
- single customer message processing
- single-product order flow
- Cash on Delivery
- Bangladesh delivery
- Google Sheets order storage

Version 1 does not support:

- audio messages
- video messages
- multiple product cart
- online payment
- marketing broadcasts
- advanced CRM
- automatic refund handling
- automatic inventory deduction
- medical diagnosis from skin/face images
- automatic product image replies

---

# Implementation Requirements for Codex

Codex must generate:

1. n8n webhook verification workflow steps
2. n8n POST message workflow steps
3. Code node for normalizing Facebook Messenger text and image payloads
4. HTTP Request node setup for Facebook Send API
5. Safe handling for unsupported messages
6. Duplicate message/order protection logic
7. Clear beginner instructions for Meta dashboard setup
8. Clear placeholders for secret values
9. Testing checklist
10. Troubleshooting guide
11. Image URL extraction logic
12. Instructions for passing image URLs to a vision-capable OpenRouter model
13. Safety logic for customer face/skin images

Codex must not require the project owner to write code manually.

All generated snippets must be copy-paste-ready.