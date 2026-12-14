# Written Yes

**Built:** 2026-12-14
**Category:** business
**One-liner:** Paste the text thread where you said yes to extra work, and get a priced change order your customer can sign on their phone.

## The problem
**Statement:** Contractors agree to add-ons ("can you also move the outlet?") by text or at the jobsite, do the work, and at final payment the customer disputes the amounts because nothing was priced or signed.

**Who has it:** Owner-operators at small remodeling, handyman and trade businesses.

**What it costs:** Legal commentary describes contractors eating hundreds or even thousands of dollars of legitimate extra work per job, plus lost trust with the owner. Many states require change orders to be written, and unsigned ones can be hard to lien or collect.

**Evidence (read 2026-12-14):**
- [JLC Legal Adviser: Getting Paid for Change Orders](https://www.jlconline.com/business/legal/legal-adviser-getting-paid-for-change-orders_o/)
- [Fine Homebuilding: Change orders can help avoid dreaded lawsuits](https://www.finehomebuilding.com/how-to/departments/commentary/change-orders-can-help-avoid-dreaded-lawsuits.aspx)
- [Wilke Fleury: The most expensive signature](https://www.wilkefleury.com/blog/the-most-expensive-signature-to-not-get-why-change-orders-matter/)
- [Levelset: Can change order items be included in the lien](https://www.levelset.com/payment-help/question/can-change-order-items-be-included-in-the-lien)

## What it does
1. Paste the customer text thread (any `Name: message` format).
2. It detects which speaker you are, highlights every customer request, and flags what you agreed to without naming a price.
3. Each add-on gets a starting labor/material guess you edit; price = (hours x rate + materials) x markup.
4. It produces a change order document, a ready-to-send "Reply YES" text, and an on-screen signature pad that stamps approval. Print or save as PDF.

## Why it matters
The usual fix is "use change order software," which means retyping the work after the fact. This starts from the evidence already on the phone, so the paperwork costs one paste.

## What it would take to make this a real product
- Share an approval link the customer opens without the app (server, signed audit trail, timestamped IP).
- iMessage/SMS import, and photo attachments for the jobsite context.
- State-specific change-order wording and lien-notice rules.
- On-device small-model extraction (e.g. transformers.js) in place of the keyword heuristics, and cost history from the contractor's own past jobs.
- Push approved orders into QuickBooks/Jobber.

## How it works
Single HTML file, vanilla JS, no network. Lines are parsed by speaker; request detection is keyword and phrase heuristics; you can toggle any line. Evidence status looks at your next three replies for agreement and a dollar figure. Signature is a pointer-event canvas exported as PNG.

## Design notes
Direction: **modern-editorial**, with a serif display face over a quiet sans UI, ink-navy on cool paper. The one memorable element is the highlighter-yellow on the customer's requests in the thread, which then become the line items on a printable paper-like document. Chosen because the product is a document; differs from the recent dark, gradient and maximalist builds. Respects reduced motion, 44px targets, 375px layout.
