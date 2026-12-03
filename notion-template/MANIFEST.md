# Manifest

The Business Brain page tree, in order. Pages with no icon have none in the template. Databases are marked.

- Business Brain 🧠 `00-business-brain.md`
  - Company 🏢 `company/00-company.md`
    - About the Business 🏠 `company/about-the-business.md`
    - Offers and Pricing 🏷️ `company/offers-and-pricing.md`
    - Brand Voice 🗣️ `company/brand-voice.md`
    - AI Team Roster 👥 `company/ai-team-roster.md`
    - Customer Journey `company/customer-journey.md`
    - Policies `company/policies.md`
    - Founder Story and Company History `company/founder-story-and-company-history.md`
    - Mission and Values `company/mission-and-values.md`
    - Who Decides What `company/who-decides-what.md`
    - Legal Must-Knows `company/legal-must-knows.md`
    - Team Directory `company/team-directory.md`
    - AI Rules `company/ai-rules.md`
  - Front Desk 🛎️ `front-desk/00-front-desk.md`
    - FAQs and Objections ❓ `front-desk/faqs-and-objections.md`
  - Sales 🤝 `sales/00-sales.md`
    - Ideal Customer Profile 🎯 `sales/ideal-customer-profile.md`
    - Sales Playbook `sales/sales-playbook.md`
    - Offer Rules `sales/offer-rules.md`
    - Competitors `sales/competitors.md`
  - Marketing 📣 `marketing/00-marketing.md`
    - Proof ⭐ `marketing/proof.md`
    - Customer Profiles in Depth `marketing/customer-profiles-in-depth.md`
    - Content Topics and Campaign Calendar `marketing/content-topics-and-campaign-calendar.md`
    - Case Study Library `marketing/case-study-library.md`
    - Marketing Signals (database) `marketing/marketing-signals.md`
    - Promotions (database) `marketing/promotions.md`
  - Client Success 💚 `client-success/00-client-success.md`
    - New Customer Onboarding `client-success/new-customer-onboarding.md`
    - How We Deliver Each Service `client-success/how-we-deliver-each-service.md`
  - Billing 🧾 `billing/00-billing.md`
    - Billing Rules `billing/billing-rules.md`
  - Owner's Office 🗂️ `owners-office/00-owners-office.md`
    - Tools and Systems 🧰 `owners-office/tools-and-systems.md`
    - SOP Library (database) `owners-office/sop-library.md`
    - Numbers That Matter `owners-office/numbers-that-matter.md`
    - Goals `owners-office/goals.md`
    - How We Make Money `owners-office/how-we-make-money.md`
    - Vendors and Partners `owners-office/vendors-and-partners.md`
    - Hiring `owners-office/hiring.md`
    - Decision Log `owners-office/decision-log.md`

Also inside pages: the Competitor Watch List database is on the Competitors page, and the Seasonal Calendar database is on the Content Topics and Campaign Calendar page.

## Building the databases

- A file marked `<!-- database -->` is an inline Notion database. It goes on its parent page where that page's `<page>` tag for it sits, with the same columns and options as the table header.
- Its gray intro line becomes the database description. Column notes (Promotions) become the column descriptions.
- The table's empty row is not a row. SOP Library gets its one SAMPLE row, with the page body the file gives.
- Competitor Watch List and Seasonal Calendar sit inside their pages: heading, gray line, then the inline database in place of the table.

In all: 39 pages and 5 databases.
