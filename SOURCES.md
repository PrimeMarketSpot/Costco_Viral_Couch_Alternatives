# Source verification checklist

`compare.html` is **unpublished** until this checklist is complete. It currently ships with
`<meta name="robots" content="noindex,nofollow">` and a visible draft banner, driven by
`BRAND.comparisonVerified` in `assets/brand.js`.

## Why this file exists

The comparison page was drafted in an environment whose network policy blocked
`polsia.com`, `preuve.ai`, and `agentaya.com`. Every competitor claim on that page came from
**search-engine extraction** of the source pages plus third-party reviews — not from reading
the live documents.

That is good enough to design a product around. It is **not** good enough to publish as fact
about a named company. Quoting a document you have not personally read is how a comparison
page becomes a defamation problem.

## Why this is still blocked (re-checked 2026-11-01)

The cause is identified, and it is **not** that these pages are hard to read — it is one
setting. `polsia.com` fails DNS resolution from this environment
(`getaddrinfo ENOTFOUND polsia.com`): the environment's network policy denies the host, so
every fetch fails before any HTTP request is made.

The fix is in the cloud environment's settings — the environment menu in the session title
bar, then **Edit** → **Network access**: either raise the access level, or add `polsia.com`
under **Allowed domains**, leaving *Allow package managers* ticked (that box is what keeps
`npm ci` working). Steps: https://code.claude.com/docs/en/cloud-environments#network-access

Once that host resolves, **every unchecked row below can be completed without the account
owner doing the reading** — the fetch, the verbatim extraction, and the archive.org snapshot
are all automatable. Until then no row may be filled in: an unreachable page produces no
quote, and a remembered or reconstructed quote is exactly the failure this file exists to
prevent.

## The rule

> Quote, never characterise. Date every retrieval. Archive every source.
> Anything that does not verify gets **cut**, not softened.

A claim that turns out to be wrong costs more than the claim was ever worth. There is no
version of this page that needs to be maximally damning — it needs to be unimpeachably
accurate, which is more persuasive anyway.

## Checklist

**Verified 2026-12-01.** Method: `polsia.com` is a client-rendered single-page app — a plain
`curl` of `/terms` and `/privacy` returns the identical 32,090-byte shell with zero occurrences of
`confidential`. Every quote below was taken from the **rendered** DOM (`document.body.innerText`)
in headless Chromium, not from the HTML source and not from search-engine extraction. Section
labels are the headings as rendered.

Archive status: snapshots exist at
`web.archive.org/web/20261121082039/https://polsia.com/terms` and
`.../20261121082332/https://polsia.com/privacy`, but `web.archive.org/save/` was refused from this
environment (connection reset) and fetching the existing snapshots returned 403, so **it is not
confirmed that either snapshot captured the rendered legal text** rather than the same empty shell.
Treat the archive row as open.

### polsia.com/terms

- [x] **Confidentiality — VERIFIED, premise holds.** `confidential` occurs **three** times, in two
      clauses (an earlier note in this file said twice; the Beta Offerings clause contains two of
      the three). Every occurrence runs from the user to the company:

      §VII.F (Beta Offerings): "If we provide you any Beta Offerings on a closed beta or
      confidential basis, we will notify you of such as part of your use of the Beta Offerings. For
      any such confidential Beta Offerings, you agree to not disclose, divulge, display, or
      otherwise make available any of the Beta Offerings without our prior written consent."

      §II (Eligibility and Accounts): "You are solely responsible for maintaining the
      confidentiality and security of your credentials."

      Neither places the company under a duty of confidence toward a submitted idea.

- [x] **Feedback clause — VERIFIED, and stronger than expected.** §VII.E: "You acknowledge and
      expressly agree that Feedback becomes the sole and exclusive property of Polsia. You hereby
      assign to Polsia any and all right, title, and interest (including, but not limited to, any
      patent, copyright, trade secret, trademark, moral rights, and any and all other intellectual
      property right) that you may have in and to any and all Feedback." Now a row on the page.

- [x] **Export after termination — VERIFIED.** §XII: "You may export your data during the 30-day
      period immediately following termination. After such period, we may delete your information."
      Not gated on an active subscription in that sentence.

- [x] **Revenue share — DRAFT WAS FALSE, CORRECTED.** The draft claimed a fee "currently 20%" on
      all customer payments. The 20% is the **advertising** platform fee on ad spend (§V.iii: "A
      platform fee (currently 20%) is applied to all advertising spend"). The fee on customer
      payments is **3%** — §VI.C: "Polsia charges a platform fee (currently 3%) on all customer
      payments received through the Services. For example, a $100 customer payment results in $97
      credited to Your Organization's balance and $3 retained by Polsia. We may adjust the fee rate
      prospectively with notice." Rate is unilaterally variable on notice, as drafted.

- [x] **Payment routing / hold / minimum / cap — DRAFT WAS FALSE ON THREE OF FOUR, CORRECTED.**
      §VI.D: "Polsia does not impose a minimum payout amount or monthly payout cap." So the $50
      minimum and the ~$500 monthly cap do not exist. The hold is **31 days**, not 14 — §VI.C:
      "Funds from customer payments are subject to a settlement period (currently 31 days) before
      becoming available for payout." Payouts do require a Stripe Connect Express account with KYC
      (§VI.D), but §VI.A makes the user the merchant of record: "You are the merchant of record for
      transactions with your customers."

- [x] **Code ownership — DRAFT WAS FALSE, CORRECTED.** The draft asserted the user does not own the
      code. §VII.A: "You retain ownership of content or inputs you provide to the Services ('Your
      Inputs') and, as between you and Polsia, outputs generated by the Services (such as marketing
      materials, website designs, and logos) specifically for Your Organization or on your behalf
      ('Your Outputs')." And §III.i: "You retain ownership of the source code and data within those
      resources." The row now says they grant ownership, because they do.

### polsia.com/privacy

- [x] **Model training — VERIFIED, and the definition holds.** §3: "We may also use Input and Output
      to improve our products and technology, because it is in our legitimate interests to improve
      and develop our Services, including by training or fine-tuning the AI models that power such
      tools." "Input" is defined in the same sentence-group as "Any information you choose to input
      or otherwise make available into our AI-powered Services, whether actively or passively" — so
      a submitted idea is squarely inside it.

      Note for the page, and the fairest point available: the same policy carves Google data out —
      "This does not apply to information received through Google APIs, which we never use to
      develop, improve or train artificial intelligence or machine learning models." They know how
      to write a no-training promise. They wrote one for Google and not for the user.

- [x] **Business transfer — VERIFIED verbatim.** §5, among the recipients of disclosure: "Third
      parties in connection with or anticipation of an asset sale, merger, acquisition, or other
      business transaction, including in the context of a bankruptcy proceeding or other
      restructuring matter, as a matter of our legitimate interests to run a successful and
      efficient business."

- [x] **Retention — VERIFIED verbatim.** §6: "We retain your information for as long as is
      reasonably necessary for the purposes specified in this Privacy Notice."

- [x] **Sensitive information advisory — CUT, as this file required.** The text is §6: "We recommend
      that you do not use unsecure channels to send us sensitive or confidential information." Read
      fairly that is boilerplate about data in transit, not about their own submission flow. This
      file said in advance that such a reading means the row is not fair and should be cut, so it is
      cut, and appears on the page only as a parenthetical noting it is about transit.

- [ ] **Third parties and subprocessors.** Still open: no published subprocessor list located.

### Still blocking publication

- [ ] **Archive confirmation.** See the archive status note above. Required before publish: the
      whole defence is being able to show what the document said on the date quoted.
- [ ] **Pricing.** `polsia.com/pricing` returns **404**. The draft's $20/$50/$200/$500/$1,000 tiers
      are unverified and must not be published. Find the real pricing surface or cut every number.
- [ ] **Trustpilot.** Not re-checked. Cite with an explicit "as of" date or leave it off.
- [ ] **Lawyer review** of the corrected page.

## When the checklist is complete

1. Replace every `¶?` in `compare.html` with a real section reference.
2. Add retrieval dates and archive.org links to each `.src` anchor.
3. Delete the `<meta name="robots" content="noindex,nofollow">` tag.
4. Set `comparisonVerified: true` in `assets/brand.js`.
5. Do all four in **one commit**, so the page is never live in a half-verified state.

## Ongoing

Source documents change. Re-verify quarterly, and keep superseded snapshots — being able to
show what a document said on the date you quoted it is the whole defence.

## Before launch

Have a lawyer read `compare.html`, the NDA in `lib/nda-text.js`, and `legal/terms.html`.
Comparative advertising that quotes accurately is on solid ground, but "solid ground" is a
judgement a qualified attorney should make, not this repository.
