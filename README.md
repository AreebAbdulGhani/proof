# Proof

**Test the design, not just the words. Predict what will work, and learn from every send — inside Adobe Express.**

An Adobe Express add-on that turns a finished design into a test, predicts what will work before the send, and writes the lesson back onto the canvas afterward — closing the loop inside the tool where the design is made.

This repository hosts the Proof concept landing page, a single static `index.html` served via GitHub Pages.

## The idea

Marketers make beautiful emails in Express, send them, and never learn which design decisions earned the clicks. Performance testing lives in enterprise marketing clouds the average Express team will never open — and even there, the insight never reaches the canvas. Proof closes that loop:

1. **Read** — understand the design's real structure via the Express Document API.
2. **Generate** — a disciplined set of variants, each changing one decision, each tagged with a hypothesis.
3. **Predict** — score each variant against the brand's own past results, read through a connected platform.
4. **Send** — the chosen variants go out, each carrying its tagged design decision.
5. **Learn** — attribute the result to the decision and write the lesson onto the next design. Not a report — a sharper starting point.

Built on a Model Context Protocol server so a brand's performance history (HubSpot, Klaviyo, Marketo, Mailchimp) is read through one consistent layer. Proof owns the link between a specific design decision in Express and the real result it produced — and that position grows stronger with every send.

## Status

Independent, self-funded prototype. First public beta targeted for **August 2026**.

## View it

Once GitHub Pages is enabled (Settings → Pages → Deploy from branch → `main` / root), the page is live at:

```
https://areebabdulghani.github.io/proof/
```

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

Proposal for the Adobe Fund for Design · Export as Email, Newsletters, or HTML · 2026
Prepared by [Areeb Abdul Ghani](https://github.com/AreebAbdulGhani)
