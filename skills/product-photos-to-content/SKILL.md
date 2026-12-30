---
name: product-photos-to-content
description: Turn real product photos into ecommerce content with the DesignerBox MCP server - clean cut-outs, lifestyle scenes, new angles, ad images in each format and short videos. Checks every picture against the real product and asks before it spends credits. Use when someone wants product photos, ad creatives, catalogue images or social pictures for an online store.
---

# Make ecommerce content from product photos with DesignerBox

The product in the picture must be the product the buyer receives. Work in this order.

## 1. Collect the facts

For each product, ask for:

- One sharp photo of the real product, with the label easy to read.
- The facts that must not change: shape, colours, materials, size, parts, printed text.
- Where the pictures go: product page, Google Shopping, Meta ads, email or social media.

If there is no real photo, stop. Do not draw the product from words, because the result is a different product.

## 2. Check the plan and the credits

- Call `get_plan_limits`. Own product photos and use in shops and ads need the Pro plan or higher. Video needs Premium.
- Call `list_image_models` for the price of each picture.
- Make a shot list: product, picture, channel, format, tool, credits. Show the total and wait for a yes.

## 3. Choose the tool

| Job | Tool | Notes |
|---|---|---|
| Cut out the product | `remove_background` | 3 credits. Returns a PNG with a transparent background |
| New background or scene | `edit_image` | `editMode`: `bgswap` or `product_image`. Set `copy` to `none` |
| Ad image | `product_ad` | Needs the product name. Set the format, such as 4:5 or 9:16 |
| Several products together | `flat_lay` | Up to 8 photos in one picture |
| Another camera angle | `photo_angles` | Rotation and tilt in degrees. The AI invents the sides it cannot see |
| Better light | `spotlight` | Direction, type and strength of the light |
| Clothes on a person | `virtual_try_on` | Use a photo of a person who agreed to it |
| Short fashion video | `fashion_video` | Premium plan. Check it with `get_video_status` |

Pass a new `clientRequestId` with each new picture. If a call fails and you try again with the same value, DesignerBox does not charge twice for 30 minutes.

## 4. Make one picture first

Make one picture for one product and show it next to the real photo. Continue with the shot list only after the person approves the style.

## 5. Check every picture

Look at each picture at full size, beside the real photo. Reject it if one answer is no:

- Is the shape the same, and does the size fit the scene?
- Is the colour the same?
- Is every word and number on the label right, letter by letter?
- Are there the same parts and the same quantity?
- Does the material look the same?
- Is the logo in the right place, and nowhere else?

Never add a fake review, a fake customer, a certificate or a price that the person did not give you.

## 6. Deliver

- Give a table: product, file link, channel, format, approved or rejected, and why.
- Name the files product_channel_number.
- Google Shopping main picture: use the real photo or a clean cut-out. No text, price, logo or border added.
- AI pictures: keep the AI metadata in the file and say that they are made with AI.

Tool names and options read from the DesignerBox MCP server on 30 December 2026. If the server says something else, trust the server.
