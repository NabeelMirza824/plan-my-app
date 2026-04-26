# Timeline & Work Breakdown Structure — FindThatCream

## What is a Work Breakdown Structure (WBS)?
A WBS breaks a large project into smaller manageable tasks.
Each task has a time estimate and a dependency — meaning some
tasks cannot start until another is finished first.

## Project Overview
- **Developer:** Solo (Nabeel)
- **Target Web Launch:** June 18, 2026
- **Approach:** Web first, mobile app added post launch
- **Foundation Deadline:** May 21, 2026 (test interview date)

---

## Phase 1: Planning and Design (Completed — April 2026)
- Task 1.1: Define app concept, target users, and core features
  (3 days) — No dependencies
- Task 1.2: Requirements analysis and SMART objectives
  (1 day) — Depends on 1.1
- Task 1.3: Risk assessment and mitigation strategies
  (1 day) — Depends on 1.1
- Task 1.4: Database design and ERD for ice cream catalog
  (2 days) — Depends on 1.1
- Task 1.5: Architecture decision — monolithic web app,
  Spring Boot backend, React frontend
  (1 day) — Depends on 1.4
- Task 1.6: Resource and budget planning
  (1 day) — Depends on 1.1

---

## Phase 2: Core Java Foundation (May 1 — May 10, 2026)
Learning and applying Core Java concepts that power the backend.

- Task 2.1: OOP fundamentals — IceCream, Brand, Retailer,
  Category classes built and tested
  (3 days) — No dependencies
- Task 2.2: Collections — managing ice cream catalog lists,
  search filtering logic
  (2 days) — Depends on 2.1
- Task 2.3: Exception handling — custom exceptions for invalid
  data entry in admin panel
  (1 day) — Depends on 2.1
- Task 2.4: JDBC — connect Java application to MySQL database
  (2 days) — Depends on 2.1

---

## Phase 3: Backend Development (May 10 — May 21, 2026)
Building the Spring Boot REST API that powers FindThatCream.

- Task 3.1: Spring Boot project setup with Maven dependencies
  (1 day) — Depends on Phase 2
- Task 3.2: Database schema creation in MySQL — ice creams,
  brands, retailers, categories tables
  (1 day) — Depends on 3.1
- Task 3.3: JPA entities and repositories for all tables
  (2 days) — Depends on 3.2
- Task 3.4: REST API endpoints — search, filter by allergen,
  get by category, get retailer availability
  (3 days) — Depends on 3.3
- Task 3.5: Admin panel backend — secure endpoints for add,
  edit, delete listings
  (2 days) — Depends on 3.4
- Task 3.6: JWT authentication for admin panel only
  (1 day) — Depends on 3.5
- Task 3.7: API testing with Postman
  (1 day) — Depends on 3.4

---

## Phase 4: Frontend Development (May 21 — June 10, 2026)
Building the React frontend — mobile first design.

- Task 4.1: React project setup with TypeScript and Vite
  (1 day) — Depends on Phase 3
- Task 4.2: Homepage — New Arrivals, Top Viral, Healthy Picks
  sections
  (3 days) — Depends on 4.1
- Task 4.3: Search bar and results page
  (2 days) — Depends on 4.1
- Task 4.4: Product detail page — ingredients, allergen info,
  retailer availability, disclaimer
  (2 days) — Depends on 4.2
- Task 4.5: Filter system — soy free, gluten free, nut free
  (1 day) — Depends on 4.3
- Task 4.6: Premium Pints section page
  (1 day) — Depends on 4.2
- Task 4.7: Foreign and Rare section page
  (1 day) — Depends on 4.2
- Task 4.8: Admin panel frontend — login and catalog
  management UI
  (2 days) — Depends on 4.4
- Task 4.9: Mobile responsiveness review and polish
  (2 days) — Depends on all 4.x tasks

---

## Phase 5: Data Entry and Testing (June 10 — June 15, 2026)
Seeding the initial catalog and testing the full app end to end.

- Task 5.1: Seed initial catalog of 50 premium ice cream
  products with verified ingredients and retailer availability
  (3 days) — Depends on Phase 4
- Task 5.2: Full end to end testing on desktop and mobile
  browser
  (1 day) — Depends on 5.1
- Task 5.3: Bug fixes from testing
  (1 day) — Depends on 5.2
- Task 5.4: Add legal disclaimer to all product pages and
  terms of use page
  (1 day) — Depends on 5.2

---

## Phase 6: Deployment (June 15 — June 18, 2026)
Launching FindThatCream to the web.

- Task 6.1: Set up cloud hosting for Spring Boot backend
  (1 day) — Depends on Phase 5
- Task 6.2: Set up database hosting for MySQL
  (1 day) — Depends on 6.1
- Task 6.3: Deploy React frontend
  (1 day) — Depends on 6.1
- Task 6.4: Purchase and configure domain findthatcream.com
  (1 day) — Depends on 6.3
- Task 6.5: Final live testing on real domain
  (1 day) — Depends on 6.4

---

## Post Launch Roadmap (After June 18, 2026)
These features are designed into the foundation from day one
so they can be added efficiently after launch:

- Expand catalog beyond 50 products
- Add remaining regional DMV local stores
- Similar pints recommendation feature
- User accounts and wishlist
- Google Maps API integration for find near me
- Native mobile app (iOS and Android) using same backend
- Community report an issue feature for stale data

---

## Total Estimated Timeline
- Phase 1: Complete
- Phase 2–3: May 1 to May 21 (foundation and backend)
- Phase 4–5: May 21 to June 15 (frontend and data)
- Phase 6: June 15 to June 18 (deployment)
- **Target Launch: June 18, 2026**