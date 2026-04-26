# Risk Assessment — FindThatCream

## What is a Risk Assessment?
Before building any application, professional developers identify
things that could go wrong and plan how to handle them.
- **Probability** — how likely is this to happen? (1=unlikely, 5=very likely)
- **Impact** — how bad would it be? (1=minor, 5=catastrophic)
- **Risk Score** — Probability x Impact (max score is 25)

## Risk Severity Scale
- 🟢 1–8: Low Risk
- 🟡 9–15: Medium Risk
- 🔴 16–25: High Risk

## Risk Table

| Risk | Probability | Impact | Score | Mitigation Strategy |
|---|---|---|---|---|
| Wrong allergen info published causing harm to user | 2 | 5 | 10 🟡 | Source all ingredient data directly from official brand websites only. Display disclaimer on every product page stating info is for guidance only and users must verify on packaging. Add report an issue button on every listing |
| Retailer availability becomes outdated after stores drop a product | 4 | 4 | 16 🔴 | Review and audit all retailer listings at minimum monthly. Add last verified date to every listing so users know how current the data is |
| Admin is too busy to update catalog regularly | 3 | 4 | 12 🟡 | Commit to minimum monthly catalog review. Design admin panel to make updates as fast as possible. Future plan includes community report feature to flag stale data |
| Brand reformulates a product and ingredient list changes | 2 | 4 | 8 🟢 | Source ingredients directly from brand websites and re-verify during monthly audits. Disclaimer on product page covers this legally |
| Unauthorized access to admin panel allowing catalog vandalism | 2 | 5 | 10 🟡 | Secure admin panel with JWT authentication and bcrypt password hashing. Admin login is completely separate from public user experience |
| App server goes down making app unavailable | 2 | 4 | 8 🟢 | Use reliable cloud hosting with uptime guarantees. Set up monitoring alerts. Design for easy redeployment |
| App performance degrades with high traffic | 2 | 3 | 6 🟢 | No user account sessions required which reduces server load significantly. Optimize database queries and add indexing. Plan for scaling if traffic grows |
| Legal complaint from a brand about product representation | 1 | 4 | 4 🟢 | Display all product info accurately sourced from official brand materials. Include terms of use and disclaimer. Never make false claims about any product |
| Key dependency or framework update breaks the app | 2 | 3 | 6 🟢 | Pin dependency versions in pom.xml. Test thoroughly before updating any major dependency |
| TikTok or primary social media platform loses relevance | 1 | 3 | 3 🟢 | App is not dependent on any single platform. Content strategy can shift to other platforms. Core value of finding premium ice cream exists independent of social media trends |

## Most Critical Risks
The two risks requiring the most attention are:

1. **Retailer availability becoming outdated (Score 16)** — this is
   the core feature of the app. If the data is wrong, users lose
   trust immediately. Monthly audits are non negotiable.

2. **Wrong allergen information (Score 10)** — this has real
   potential to harm users with serious allergies. Sourcing
   directly from brands and displaying clear disclaimers is
   mandatory from day one.