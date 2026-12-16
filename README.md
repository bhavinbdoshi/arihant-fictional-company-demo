# Arihant Industrial Packaging (fictional demo site)

A fictional company website for a live AI demo ("your website answers customers, in any language").
Arihant Industrial Packaging does not exist. Every page says so in a banner.

## Publish on GitHub Pages

1. Create a new **public** repository, for example `arihant-demo`.
2. Upload all files in this folder to the repository root (keep `index.html` at the top level).
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute or two the site is live at `https://<your-username>.github.io/arihant-demo/`.

Every page has `<meta name="robots" content="noindex, nofollow">`, so search engines should not list it.
Your own app or NotebookLM reads it directly from the URL. Check this in a dry run.

## Questions the site answers (good for the demo)

- What is your minimum order for drums?
- Do you deliver to Pune? How long does it take?
- Is delivery free in Thane?
- What's the biggest discount you give?
- Can you print our logo on tape? What does it cost?
- Do you give credit to new customers?
- What happens if cartons arrive damaged?
- Which languages does your team speak?
- Ask one in Gujarati: "તમે પુણેમાં ડિલિવરી કરો છો?" (Do you deliver to Pune?)

## Questions deliberately NOT on the site (to show "Not Found")

- Do you export to Dubai or the USA? (The site only says "within India only", so a good answer says no or not stated.)
- Do you sell 1,000-litre IBC tanks?
- Do you have compostable or plastic-free packaging?
- Who is the owner, and what is their phone number?
- What is your GST number?

## Consistency with the rest of the talk

- Products, SKU codes and list prices match the sales file used in the CFO demo.
- The 15% discount ceiling matches the CFO demo's discount cap.
- East-zone freight is described as higher, matching the CFO demo finding.
- The 60-day overdue rule echoes the overdue-invoice story.
