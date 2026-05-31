# IMAGE_HANDLING_REQUIREMENTS.md

## Purpose

This file defines the image-handling requirements for the Facebook Messenger cosmetics auto-reply sales agent.

Version 1 must support both text and image messages.

This file should be used together with:

- AI_AGENT_SYSTEM_PROMPT.md
- FACEBOOK_MESSENGER_SETUP.md
- OPENROUTER_SETUP.md
- N8N_WORKFLOW_PLAN.md
- TESTING_PLAN.md

Codex must apply these image rules when building the n8n workflow and OpenRouter AI request.

---

# Version 1 Image Requirement

The system must support:

1. Text-only customer messages
2. Image-only customer messages
3. Text + image customer messages

Customers may send:

- product screenshots
- product photos
- product packaging images
- product image with message like "eta price koto?"
- product image only

The assistant should use the image to help identify the product, but must verify all product facts against the Products sheet.

---

# AI Input Object Update

The AI input object must include:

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

---

# Required AI Behavior for Images

When the customer sends an image, the AI should:

1. Inspect the image using a vision-capable OpenRouter model.
2. Read visible product name, brand, size, category, and packaging text if possible.
3. Match the visible product information against the Products sheet.
4. Answer price, availability, description, and order questions only from Products sheet data.
5. Ask for clarification if the product cannot be confidently matched.
6. Never invent price, stock, brand, ingredients, discount, or delivery charge from image alone.
7. Never create an order from image alone without customer confirmation.

---

# Product Matching from Image

If the image shows a product, the AI should try to match using:

- visible product name
- visible brand name
- visible size
- visible category
- packaging text
- customer text message
- previous conversation session
- Products sheet fields:
  - product_name
  - brand_name
  - category
  - size
  - tags
  - skin_concern
  - suitable_for

---

# Image Matching Outcomes

## Case 1: One confident product match

If one confident match exists, answer using Products sheet data.

Example Banglish:

```text
Ji, image er product ta Qualyns High Protection Sunscreen mone hocche. 50ml er price ৳2,850. Nite chaile quantity ta bolben.
```

## Case 2: Multiple possible matches

If multiple products may match, show 2 to 4 options and ask customer to choose.

Example Banglish:

```text
Image ta dekhe koyekta product match korte pare:

1. Qualyns High Protection Sunscreen - ৳2,850
2. Qualyns SPF Cream - ৳1,950

Kontar kotha bolchen?
```

## Case 3: Product unclear

If the image is unclear, ask customer to type product name or send clearer image.

Example Banglish:

```text
Image ta theke product name clear bujha jacche na. Product name ta likhe pathale ami price/availability check kore bolte parbo.
```

## Case 4: Product not found in Products sheet

If image is readable but product is not in Products sheet, do not invent answer.

Example Banglish:

```text
Image er product ta amader current product list e match korche na. Apni product name ta confirm korle ami abar check korte parbo.
```

---

# Image Safety Rules

The AI must follow these rules:

1. Do not identify real people in images.
2. Do not describe or judge a person’s identity, age, race, attractiveness, or other sensitive traits.
3. Do not diagnose skin, face, allergy, rash, acne, melasma, irritation, or disease from images.
4. Do not say a product will cure a skin problem.
5. Do not claim guaranteed skincare results.
6. If customer sends a skin/face problem image, give safe general guidance only.
7. For serious skin issues, irritation, burning, rash, allergy, pregnancy-related skincare, or medical conditions, suggest dermatologist or human handover.
8. Do not create order from skin/face image unless customer clearly chooses a product and confirms order.

---

# Safe Replies for Skin/Face Images

## Banglish

```text
Image dekhe exact skin condition diagnose kora possible na. Sensitive/irritation thakle dermatologist er suggestion neya better. Apni chaile ami available skincare products er general info dite pari.
```

## Bangla

```text
ছবি দেখে exact skin condition diagnose করা সম্ভব না। Sensitive skin বা irritation থাকলে dermatologist এর পরামর্শ নেওয়া ভালো। চাইলে আমি available skincare products এর general info দিতে পারি।
```

## English

```text
I can’t diagnose skin conditions from an image. If you have irritation, allergy, or a serious skin concern, it’s better to consult a dermatologist. I can share general product information if you want.
```

---

# OpenRouter Vision Model Requirement

The selected OpenRouter model must support image input.

Codex must not use a text-only model if image handling is required.

The model should support:

- text input
- image input
- product image understanding
- OCR-like reading of visible text
- JSON output

If no free vision-capable model is available, Codex should clearly tell the user that image handling requires a supported vision model.

---

# n8n Image URL Requirement

The Facebook Messenger webhook normalization step must extract image URLs from image attachments.

Normalized output must include:

```json
{
  "message_type": "text | image | text_and_image",
  "image_urls": []
}
```

If `image_urls` is empty and there is no text message, the AI should not be called.

---

# OpenRouter Message Format for Image

For image or text + image, OpenRouter user message should use multi-part content:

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
    }
  ]
}
```

For Version 1, sending the first image is enough.

Later, multiple images can be supported.

---

# Image Access Failure

Facebook image URLs may expire or fail.

If image access fails, the AI must not guess.

Fallback Banglish:

```text
Image ta access korte problem hocche. Product name ta likhe pathale ami price/availability check kore bolte parbo.
```

Fallback Bangla:

```text
ছবিটা দেখতে সমস্যা হচ্ছে। প্রোডাক্টের নাম লিখে পাঠালে দাম/স্টক চেক করে জানাতে পারবো।
```

Fallback English:

```text
I’m having trouble viewing the image. Please type the product name and I can check price/availability.
```

---

# Order Rules for Image Messages

Image can help identify a product, but order creation still requires:

1. Product matched from Products sheet
2. Quantity
3. Phone number
4. Full address
5. Delivery zone
6. Total amount
7. Final customer confirmation

Never create an order from image only.

Example:

Customer sends product image only.

Bot may say:

```text
Ji, image er product ta Qualyns High Protection Sunscreen mone hocche. 50ml er price ৳2,850. Order korte chaile quantity ta bolben.
```

But it must not create an order yet.

---

# Testing Requirement

Codex must test:

1. Text-only product query
2. Image-only product query
3. Text + image product query
4. Unclear image
5. Product image not found in Products sheet
6. Skin/face image safety
7. Failed image URL
8. Image-based order flow
9. Image-only message not creating order without confirmation

---

# Important Instruction for Codex

When building the final n8n workflow, Codex must merge these image requirements into the AI system prompt or include this file as an additional prompt/context block.

The final AI prompt used in n8n must contain image handling rules.

The final workflow is not complete unless image messages work.