# AI product photos for ecommerce: make store content with Claude and the DesignerBox MCP

Turn one real product photo into clean cut-outs, lifestyle scenes, ad images and short videos from a Claude chat. This repo has one Claude skill, five prompts, an example shot list and the picture rules for Google Shopping and Meta ads.

The skill has one rule above all: the product in the picture must be the product the buyer receives.

[Get the skill](skills/product-photos-to-content/SKILL.md) | [Example shot list](examples/shot-list.csv) | [Read our guide to AI product photos](https://www.levercrew.com/blog/ai-product-photography-for-ecommerce/) | [Español](README.es.md)

## What you can make

| Content | DesignerBox tool | Use it for |
|---|---|---|
| Clean cut-out | `remove_background` | Product page, Google Shopping |
| Product in a scene | `edit_image` | Product page, email, social media |
| Ad image in each format | `product_ad` | Meta ads, stories |
| Several products in one picture | `flat_lay` | Sets, gift guides, email |
| New camera angle | `photo_angles` | Ideas for a scene, not proof of what the back looks like |
| Better light | `spotlight` | Dark or flat photos |
| Clothes on a person | `virtual_try_on` | Fashion, with a photo of a person who agreed |
| Short fashion video | `fashion_video` | Reels and ads, Premium plan |

## Set up in 5 minutes

**1. Check your plan.** Your own product photos and the licence for shops and ads start on DesignerBox Pro, €35 a month with monthly billing (price seen in Spain on 30 December 2026). Video starts on Premium, €75. Pictures from the Free and Basic plans are for personal use. Each picture uses credits from your plan. From 1 January 2027, only businesses with a valid VAT number can buy a paid plan in the EU.

**2. Connect DesignerBox.** In Claude, add a custom connector with the address `https://mcp.designerbox.ai/api` and sign in. In Claude Code, run this command, then type `/mcp` and sign in:

```bash
claude mcp add --transport http designerbox https://mcp.designerbox.ai/api
```

**3. Add the skill.** In Claude Code:

```bash
npx skills add levercrew/ai-product-photos-ecommerce
```

In the Claude app, make a ZIP file of the folder `skills/product-photos-to-content` and upload it where your account shows skills. Steps: [how to install a Claude skill](https://www.levercrew.com/claude-skills/how-to-install/).

Then ask: "Make four pictures of this product for my store. Show me the plan and the credits first."

## Five prompts to copy

Attach your real product photo each time and change the details of our example.

### 1. Shot list

~~~text
I attached photos of 3 products and a list of facts for each one. Plan 4 pictures for
each product: one clean cut-out, one in use, one close detail and one ad. Make a table
with product, picture, channel, format, DesignerBox tool and credits. Give me the total
credits. Do not make anything until I approve the list.
~~~

### 2. Clean product photo

~~~text
Remove the background from this photo in DesignerBox. Show me the result next to the
original. Check the edges, the colour and every word on the label. Do not add a shadow,
text or a logo.
~~~

### 3. Product in use

~~~text
Put this product in a real scene: a wooden packing table in a small shop, soft daylight
from the left. Keep the shape, colour, label and size exactly as in my photo. No people
and no added text. Make 2 versions in 4:5 and tell me which details changed.
~~~

### 4. Ad in two formats

~~~text
Make an ad image for this product in 4:5 and in 9:16. The point of the ad: the base
locks without tape. Use a plain background and leave free space at the top for a
headline. Do not write any text on the picture. Tell me the credits before you start.
~~~

### 5. Product check

~~~text
Compare each picture you made with my original photo. Make a table with shape, colour,
label text, parts, material and size in the scene. Write SAME or CHANGED in each cell
and say what changed. Mark every picture with a change as REJECTED.
~~~

## Check each picture before it goes live

AI draws the product again in every picture, so a detail that is right in one can be wrong in the next.

- [ ] Same shape, and a size that fits the scene
- [ ] Same colour as the real product
- [ ] Every word and number on the label is right
- [ ] Same parts and same quantity
- [ ] Same material and finish
- [ ] Logo in the right place, and nowhere else
- [ ] No fake review, fake customer or certificate

## Picture rules by channel

| Channel | Rule |
|---|---|
| Google Shopping, main picture | Shows the exact item, at least 500 x 500 px. No price, text, watermark, border or added logo |
| Google Shopping, AI pictures | The file must keep the IPTC tag `trainedAlgorithmicMedia`. Check it after you compress the file |
| Facebook feed ad | 4:5, 1440 x 1800 px |
| Instagram Reels ad | 9:16, 1440 x 2560 px. Keep text out of the top 14% and the bottom 35% |
| European Union | Since 2 August 2026, companies must disclose realistic AI pictures that could pass as real |

Sources: [Google image rules](https://support.google.com/merchants/answer/6324350?hl=en), [Google rules for AI pictures](https://support.google.com/merchants/answer/14743464?hl=en), [Meta image ads](https://www.facebook.com/business/ads-guide/update/image), [Meta Reels ads](https://www.facebook.com/business/ads-guide/update/video/instagram-reels), [EU AI Act, Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50). This is not legal advice.

## From picture to post

To turn the approved pictures into carousels and schedule them, use our second repo: [Claude Design to social media](https://github.com/levercrew/claude-design-social-media).

## Questions

### Can Claude make product photos?

Claude plans, writes and checks. The pictures come from an image tool that you connect, such as DesignerBox. Claude calls that tool from the chat.

### Can AI product photos replace a photo shoot?

For new scenes and formats, often yes, if you start from one sharp and true photo. For a new product you still need one real photo first.

### Can I use AI pictures as the main picture in Google Shopping?

Google accepts AI pictures that keep their AI metadata and show the exact item. Our own rule is stricter: the main picture stays a real photo or a clean cut-out of one.

## What we checked

We read the tool names and options from the DesignerBox MCP server on 30 December 2026, and the plan rules on its price page. This skill is version 1. If a step fails in your setup, [open an issue](https://github.com/levercrew/ai-product-photos-ecommerce/issues).

## About

This repo is kept by [LeverCrew](https://www.levercrew.com/), an AI marketing agency for sales and marketing teams, based in Barcelona and Madrid. We make [AI content for online stores](https://www.levercrew.com/ai-content/). One of our founders runs DesignerBox. Contact: info@levercrew.com

## Licence

Free to use, change and share, also at work: [MIT licence](LICENSE). Product names and trademarks belong to their owners.
