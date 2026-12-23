# Change Order

**Built:** 2026-12-23 | **Category:** business | **Design:** monochrome-type-led

## The problem
**Statement:** A client says "while you're here, can you also..." and the contractor does it on a handshake.
**Who has it:** Remodelers, general contractors and subcontractors on small residential and light commercial jobs.
**What it costs:** Many contracts make a signed written change a condition of payment, so unapproved extra work often goes unpaid, or turns into a dispute that has to be won in court.
**Evidence (read 2026-12-23):**
- [What happens if I do extra work without a written change order (Rocket Lawyer)](https://www.rocketlawyer.com/q-and-a/answer/what-happens-if-i-do-extra-work-without-a-written-change-order)
- [No Written Change Order? No Problem! (Bradley)](https://www.bradley.com/insights/publications/2023/04/no-written-change-orderno-problem-court-sides-with-subcontractor-in-payment-dispute): even a win took litigation.
- [Do change orders need to be in writing (Fennemore)](https://www.fennemorelaw.com/do-change-orders-need-to-be-in-writing-and-other-things-that-might-surprise-you/)

**What it would take to make this a real product:** contract-specific clause templates by state, photo attachments, PDF generation and e-signature audit trail, QuickBooks/Buildertrend sync, remote approval links for absent owners, and legal review of the approval language.

## What it does
Describe the change, add priced lines (labor, material, sub, equipment), set overhead and profit and schedule days. A live document shows the total, the new contract amount and a status bar that reads "Don't start this work" until both parties sign on screen. Then print/save PDF, copy a text-message version, or save to a local log that auto-sums earlier signed changes per project.

## How it works
Vanilla JS, single file, no network. Signatures are pointer-event canvases exported as PNG. The log lives in localStorage. Print CSS isolates the document.

## Design notes
Monochrome-type-led: pure black and white, Helvetica-family type, a huge tabular total as the one memorable element, hard offset shadows on press. Differs from recent builds (dataviz, editorial, high-contrast, dark, swiss, organic) by having no color at all and letting the price carry the page.
