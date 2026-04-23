# Timeline & Work Breakdown Structure — Student Grade Tracker

## What is a Work Breakdown Structure (WBS)?
A WBS is how professional developers break a large project into smaller,
manageable tasks. Each task has a time estimate and a dependency —
meaning some tasks cannot start until another task is finished first.

## Project Timeline

### Phase 1: Design (Week 1-2)
- Task 1.1: Gather requirements from teachers and administrators (2 days) — No dependencies
- Task 1.2: Create database schema (2 days) — Depends on 1.1
- Task 1.3: Design UI wireframes (3 days) — Depends on 1.1
- Task 1.4: Write API specifications (2 days) — Depends on 1.2

### Phase 2: Development (Week 3-6)
- Task 2.1: Set up project structure and dependencies (1 day) — Depends on Phase 1
- Task 2.2: Build database and tables (2 days) — Depends on 2.1
- Task 2.3: Build teacher login and authentication (3 days) — Depends on 2.2
- Task 2.4: Build student login and authentication (2 days) — Depends on 2.3
- Task 2.5: Build grade entry and editing features (4 days) — Depends on 2.4
- Task 2.6: Build automatic GPA calculation logic (3 days) — Depends on 2.5
- Task 2.7: Build report card PDF generation (3 days) — Depends on 2.6

### Phase 3: Testing (Week 7-8)
- Task 3.1: Write unit tests for grade calculation logic (2 days) — Depends on 2.6
- Task 3.2: Test login and authentication security (2 days) — Depends on 2.3, 2.4
- Task 3.3: Perform full system testing with sample data (3 days) — Depends on all Phase 2 tasks
- Task 3.4: Fix bugs found during testing (3 days) — Depends on 3.3

### Phase 4: Deployment (Week 9-10)
- Task 4.1: Set up production server (2 days) — Depends on Phase 3
- Task 4.2: Deploy application to server (1 day) — Depends on 4.1
- Task 4.3: Train teachers and administrators on how to use the system (2 days) — Depends on 4.2
- Task 4.4: Monitor system and fix any live issues (3 days) — Depends on 4.2

## Total Estimated Time: 10 Weeks