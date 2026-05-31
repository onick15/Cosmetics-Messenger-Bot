# OPENROUTER_SETUP.md

## Purpose

This file explains how OpenRouter should be used in the n8n Facebook Messenger cosmetics auto-reply project.

The project owner is a beginner, so Codex must provide complete copy-paste-ready setup instructions for n8n.

---

# What OpenRouter Does in This Project

OpenRouter is used as the AI/LLM provider.

n8n will send customer message data, Google Sheets product data, FAQ data, settings, conversation memory, and customer image URLs to OpenRouter.

OpenRouter will return structured JSON.

n8n will then use that JSON to:

1. Send a customer reply
2. Update conversation memory
3. Create an order if confirmed
4. Create a human handover if needed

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

The AI should use the image to help identify visible product name, brand, size, packaging text, or label information.

The AI must still verify product details against the Products sheet before giving price, stock, discount, or order confirmation.

---

# Recommended Model Strategy

Use a free OpenRouter vision-capable model first for testing.

After the workflow is stable, use a stronger paid or low-cost vision-capable model for better reliability.

## Important

Do not hardcode one free model permanently.

Free model availability and limits can change.

Codex should make the model configurable using one easy variable or setting, such as:

OPENROUTER_MODEL_ID

Example placeholder:

OPENROUTER_MODEL_ID=your-selected-openrouter-vision-model-id

The project owner should choose the current available model from the OpenRouter model list/dashboard.

---

# Required Model Capability

Because the project must understand customer images, the selected OpenRouter model must support image input / vision.

The model should be good at:

1. JSON output
2. Image understanding
3. OCR or reading visible product text from screenshots/photos
4. Bangla understanding
5. Banglish understanding
6. Short natural replies
7. Product/order reasoning
8. Following strict instructions

Avoid models that often break JSON format.

Avoid text-only models because they cannot process product screenshots or customer images.

---

# Model Selection Rule for Codex

Codex must not assume a permanent model ID.

Codex should provide a placeholder and explain exactly where the user should paste the selected OpenRouter model ID in n8n.

Recommended variable name:

OPENROUTER_MODEL_ID

Codex should instruct the user to select an OpenRouter model that supports:

- text input
- image input
- JSON output or structured output

---

# n8n HTTP Request Node Setup

Use an HTTP Request node to call OpenRouter.

## Method

POST

## URL

https://openrouter.ai/api/v1/chat/completions

## Headers

Use these headers:

Authorization: Bearer YOUR_OPENROUTER_API_KEY

Content-Type: application/json

Optional but recommended:

HTTP-Referer: YOUR_WEBSITE_OR_FACEBOOK_PAGE_URL

X-OpenRouter-Title: Facebook Cosmetics Auto Reply Agent

---

# Request Body for Text-Only Message

Use this when the customer sends only text and no image.

```json
{
  "model": "{{ $json.openrouter_model_id }}",
  "messages": [
    {
      "role": "system",
      "content": "{{ $json.system_prompt }}"
    },
    {
      "role": "user",
      "content": "{{ JSON.stringify($json.ai_input_object) }}"
    }
  ],
  "temperature": 0.3,
  "response_format": {
    "type": "json_object"
  },
  "plugins": [
    {
      "id": "response-healing"
    }
  ]
}
```

---

# Request Body for Image or Text + Image Message

Use this when the customer sends an image, or text with an image.

OpenRouter vision-capable models can receive multi-part message content.

The user message should contain:

1. Text instruction/context first
2. One or more image_url entries after the text

```json
{
  "model": "{{ $json.openrouter_model_id }}",
  "messages": [
    {
      "role": "system",
      "content": "{{ $json.system_prompt }}"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "{{ JSON.stringify($json.ai_input_object) }}"
        },
        {
          "type": "image_url",
          "image_url": {
            "url": "{{ $json.image_urls[0] }}"
          }
        }
      ]
    }
  ],
  "temperature": 0.3,
  "response_format": {
    "type": "json_object"
  },
  "plugins": [
    {
      "id": "response-healing"
    }
  ]
}
```

---

# Multiple Image Handling

Version 1 should support at least one image.

If multiple images are received, Codex can either:

1. Send only the first image to OpenRouter, or
2. Send all images as separate `image_url` content items if the selected model supports multiple images.

Beginner recommendation:

For Version 1, send only the first image.

Later improvement:

Send all image URLs in separate content blocks.

Example multi-image structure:

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "{{ JSON.stringify($json.ai_input_object) }}"
    },
    {
      "type": "image_url",
      "image_url": {
        "url": "{{ $json.image_urls[0] }}"
      }
    },
    {
      "type": "image_url",
      "image_url": {
        "url": "{{ $json.image_urls[1] }}"
      }
    }
  ]
}
```

---

# AI Input Object

The user message text sent to OpenRouter should include this JSON object as text.

```json
{
  "customer_message": "",
  "facebook_user_id": "",
  "customer_facebook_name": "",
  "current_datetime": "",
  "message_type": "text | image | text_and_image",
  "image_urls": [],
  "products": [],
  "settings": {},
  "faq": [],
  "conversation_session": {}
}
```

The `image_urls` array should come from the Facebook Messenger attachment payload.

---

# Image Understanding Rules

The model should use the image to help identify:

1. Visible product name
2. Brand name
3. Product category
4. Size
5. Label text
6. Packaging details
7. Whether the image is likely a product screenshot or product photo

The model must not use the image alone to invent:

- price
- stock
- discount
- delivery charge
- ingredients
- claims
- order information

After identifying visible text/details from image, the AI must match against Products sheet.

If no product match is found, ask for clarification.

---

# Image Safety Rules

The AI must follow these rules for customer images:

1. Do not identify real people in images.
2. Do not make medical diagnosis from skin/face images.
3. If customer sends a face/skin problem image, do not diagnose.
4. For skin concern images, suggest general product guidance only if product data supports it.
5. For serious skin issues, irritation, allergy, burning, rash, pregnancy-related skincare, or medical condition, create human handover or suggest dermatologist.
6. Never claim guaranteed skincare results from an image.
7. Never create an order based only on an image without customer confirmation.
8. Never guess exact product price from image only.
9. Always verify product details against Products sheet before giving price or availability.

---

# Product Image Matching Rule

If customer sends an image and asks:

- eta price koto?
- available?
- eta ache?
- details?
- nibo
- order korbo

The AI should:

1. Inspect the image.
2. Extract visible product name/brand/size if possible.
3. Search the Products data.
4. If one confident match is found, answer using Products sheet data.
5. If multiple matches are found, ask the customer to choose.
6. If no confident match is found, ask customer to type the product name or send a clearer image.

Example Banglish reply if product matched:

"Ji, image er product ta Qualyns High Protection Sunscreen mone hocche. 50ml er price ৳2,850. Nite chaile quantity ta bolben."

Example Banglish reply if unclear:

"Image ta theke product name clear bujha jacche na. Product name ta likhe pathale ami price/availability check kore bolte parbo."

---

# System Prompt

The system prompt must be copied from:

docs/AI_AGENT_SYSTEM_PROMPT.md

In n8n, Codex should provide a simple way to paste or load this full system prompt.

For the first beginner version, it is acceptable to paste the full system prompt directly into the OpenRouter HTTP Request node.

Later, this can be moved to a variable or file.

---

# Recommended Model Parameters

Use these starting values:

temperature: 0.3

response_format: json_object

timeout: 30 to 60 seconds

max_tokens: 2000 to 4000 if available

stream: false

## Why temperature 0.3

This project needs reliable structured output and accurate order handling.

Lower temperature helps reduce random behavior.

---

# Expected OpenRouter Response

OpenRouter usually returns the model response inside:

choices[0].message.content

The content should be JSON text.

n8n must parse:

choices[0].message.content

into an object.

---

# JSON Parse Safety

The n8n workflow must include a Code node after the OpenRouter call to safely parse JSON.

If parsing fails:

1. Do not create order
2. Do not update order data incorrectly
3. Create human handover if possible
4. Reply with a safe fallback message

Fallback Banglish message:

"Sorry, ami ekhon reply korte ektu problem face korchi. Admin team shortly check korbe."

Fallback Bangla message:

"দুঃখিত, এখন রিপ্লাই করতে একটু সমস্যা হচ্ছে। অ্যাডমিন টিম দ্রুত দেখে নেবে।"

Fallback English message:

"Sorry, we are having a small issue replying right now. Our admin team will check shortly."

---

# Example n8n Code Node: Build OpenRouter Messages

Codex should create a Code node before the OpenRouter HTTP Request node.

This Code node should build the correct `messages` array depending on whether image URLs exist.

```javascript
const systemPrompt = $json.system_prompt || "";
const aiInputObject = $json.ai_input_object || {};
const imageUrls = Array.isArray(aiInputObject.image_urls) ? aiInputObject.image_urls : [];

const userText = JSON.stringify(aiInputObject);

const userContent = [
  {
    type: "text",
    text: userText
  }
];

if (imageUrls.length > 0) {
  userContent.push({
    type: "image_url",
    image_url: {
      url: imageUrls[0]
    }
  });
}

const messages = [
  {
    role: "system",
    content: systemPrompt
  },
  {
    role: "user",
    content: imageUrls.length > 0 ? userContent : userText
  }
];

return [
  {
    json: {
      openrouter_model_id: $json.openrouter_model_id,
      messages,
      temperature: 0.3,
      response_format: {
        type: "json_object"
      },
      plugins: [
        {
          id: "response-healing"
        }
      ]
    }
  }
];
```

---

# Example n8n HTTP Request Body After Message Builder

If using the message builder Code node above, the OpenRouter HTTP Request body can be:

```json
{
  "model": "={{ $json.openrouter_model_id }}",
  "messages": "={{ $json.messages }}",
  "temperature": "={{ $json.temperature }}",
  "response_format": "={{ $json.response_format }}",
  "plugins": "={{ $json.plugins }}"
}
```

Codex should adapt this to the exact n8n HTTP Request node format.

---

# Example n8n Code Node: Parse OpenRouter JSON

Codex should create a Code node similar to this after the OpenRouter HTTP Request node:

```javascript
const rawContent =
  $json?.choices?.[0]?.message?.content ||
  $json?.message?.content ||
  "";

let parsed;

try {
  parsed = JSON.parse(rawContent);
} catch (error) {
  parsed = {
    reply_to_customer: "Sorry, ami ekhon reply korte ektu problem face korchi. Admin team shortly check korbe.",
    detected_language: "Banglish",
    intent: "human_handover",
    confidence: "low",
    matched_products: [],
    selected_product: {
      product_id: "",
      product_name: "",
      sku: "",
      brand_name: "",
      category: "",
      size: "",
      color: "",
      unit_price: 0,
      stock_status: "unknown"
    },
    order_draft: {
      product_id: "",
      sku: "",
      product_name: "",
      brand_name: "",
      category: "",
      size: "",
      color: "",
      quantity: 0,
      unit_price: 0,
      subtotal: 0,
      delivery_zone: "",
      delivery_charge: 0,
      total_amount: 0,
      customer_given_name: "",
      phone: "",
      full_address: "",
      district: "",
      area: "",
      payment_method: "Cash on Delivery"
    },
    missing_fields: [],
    order_stage: "handover",
    should_create_order: false,
    should_update_session: true,
    should_create_handover: true,
    handover_reason: "ai_uncertain",
    session_update: {
      current_intent: "human_handover",
      interested_product_id: "",
      interested_product_name: "",
      cart_json: "",
      missing_fields: "",
      conversation_summary: "AI response JSON parsing failed."
    },
    internal_note: `OpenRouter JSON parse failed: ${error.message}`
  };
}

return [{ json: parsed }];
```

---

# Recommended Error Handling

Handle these errors:

1. OpenRouter timeout
2. OpenRouter API key invalid
3. Model unavailable
4. Free model quota exceeded
5. Invalid JSON response
6. Empty response
7. Rate limit error
8. Image URL inaccessible
9. Selected model does not support images
10. Image too large or expired

Customer fallback should be polite and should not mention OpenRouter, API, token, quota, JSON, or technical details.

---

# Image URL Access Notes

Facebook Messenger image attachment URLs may be temporary or may require access handling.

Codex should design the workflow so image URLs are sent to OpenRouter quickly after receiving the webhook.

If the image URL fails:

1. Do not guess the product.
2. Ask customer to resend image or type product name.
3. Do not create order from failed image understanding.

Fallback Banglish:

"Image ta access korte problem hocche. Product name ta likhe pathale ami price/availability check kore bolte parbo."

Fallback Bangla:

"ছবিটা দেখতে সমস্যা হচ্ছে। প্রোডাক্টের নাম লিখে পাঠালে দাম/স্টক চেক করে জানাতে পারবো।"

Fallback English:

"I’m having trouble viewing the image. Please type the product name and I can check price/availability."

---

# API Key Safety

Never place the OpenRouter API key directly inside public files.

Use n8n credentials or n8n environment variables.

Do not commit API keys to GitHub.

Do not paste API keys into markdown files.

---

# Free Model Quota Note

The project owner has a topped-up OpenRouter account and wants to use free model quota.

Codex should still design the workflow so the model can be changed easily later without rebuilding the whole workflow.

Because images require a vision-capable model, the chosen free model must support image input.

If no suitable free vision model is available, Codex should clearly explain that image handling requires switching to a supported vision model.

---

# Validation Checklist

Before moving to Facebook live testing, confirm:

1. OpenRouter API key works
2. Selected model supports image input
3. Selected model returns valid JSON
4. Banglish messages are understood
5. Bangla messages are understood
6. Product price questions work by text
7. Product price questions work by image
8. FAQ questions work
9. Order confirmation does not happen too early
10. Orders are created only after confirmation
11. SKU is never shown to customers
12. Failed AI response creates safe fallback
13. Failed image access creates safe fallback
14. Image-only message does not create order without confirmation
15. Skin/face image does not trigger medical diagnosis