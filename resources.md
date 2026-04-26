# Resource Planning — FindThatCream

## What is Resource Planning?
Resource planning identifies everything needed to build and
launch the project before work begins. Planning this early
prevents budget surprises and delays during development.

---

## 1. Human Resources
FindThatCream is currently a solo project. These are the roles
one person is covering and what each is responsible for.

| Role | Responsibility |
|---|---|
| Full Stack Developer (Nabeel) | Backend API, database, frontend, deployment |
| App Admin and Curator (Nabeel) | Adding ice cream listings, verifying ingredients, updating retailer availability |
| UI/UX Designer (Nabeel) | App layout, mobile first design, user experience |
| QA Tester (Nabeel) | Testing all features before launch |

**Future roles if the app grows:**
- A part time data entry person to help expand the catalog
- A UI/UX designer for a more polished visual identity
- A mobile developer for native iOS and Android apps

---

## 2. Technical Resources
These are the tools and technologies used to build FindThatCream.

| Tool | Purpose | Cost |
|---|---|---|
| IntelliJ IDEA | Java and Spring Boot development | Free (Community Edition) |
| MySQL | Relational database for ice cream catalog | Free |
| MySQL Workbench | Database GUI for managing data | Free |
| Spring Boot | Java backend framework | Free open source |
| React with TypeScript | Frontend web application | Free open source |
| Maven | Dependency and build management | Free |
| GitHub | Version control and portfolio | Free |
| Postman | Testing REST API endpoints | Free |
| Figma | UI wireframes and design mockups | Free tier |
| Oracle Cloud | Backend hosting at launch | Free tier |
| Namecheap | Domain registration | ~$7 first year |
| Vite | React build tool | Free open source |

---

## 3. Budget Estimate

### Current Budget: $0
FindThatCream is being built entirely on free tiers and open
source tools during the development phase.

### Phase 1 Launch Budget (June 2026)

| Item | Cost | Frequency | Notes |
|---|---|---|---|
| findthatcream.com domain | $7 - $15 | Per year | First year promo pricing via Namecheap or Hostinger |
| Backend hosting | $0 | Monthly | Oracle Cloud Always Free Tier |
| Database hosting | $0 | Monthly | Included in Oracle Cloud free tier |
| Frontend hosting | $0 | Monthly | Vercel or Netlify free tier for React apps |
| **Total Phase 1 Cost** | **~$7 - $15** | **One time** | **Just the domain name** |

### Future Budget (Post Launch — When Revenue Allows)

| Item | Estimated Cost | Purpose |
|---|---|---|
| DigitalOcean hosting upgrade | $4/month | Better performance as traffic grows |
| Apple Developer Account | $99/year | Required to publish on iOS App Store |
| Google Play Developer Account | $25 one time | Required to publish on Android |
| Google Maps API | Pay per use | Find near me feature when added |
| Professional UI/UX design | Variable | Polished visual identity |
| **Estimated monthly post launch** | **~$4 - $20/month** | **Scales with growth** |

---

## 4. Extensibility Plan
FindThatCream is being built from day one so that every future
feature can be added without rebuilding the foundation.

| Future Feature | What Makes it Easy to Add |
|---|---|
| Native mobile app | Same Spring Boot backend, just add React Native frontend |
| Google Maps integration | API call added to existing retailer availability feature |
| User accounts and wishlist | Spring Security already built in, just add user tables |
| Expanded catalog | Admin panel already exists, just add more entries |
| More regional stores | Database already designed to support any retailer |
| Similar pints feature | Query already possible with existing database structure |