# Risk Assessment — Student Grade Tracker

## What is a Risk Assessment?
Before building any application, professional developers identify things that could
go wrong and plan how to handle them. This is called a risk assessment.
- **Probability** — how likely is this to happen? (1 = unlikely, 5 = very likely)
- **Impact** — how bad would it be if it happened? (1 = minor, 5 = catastrophic)
- **Risk Score** — Probability x Impact (higher score = more serious risk)

## Risk Table

| Risk                                             | Probability (1-5) | Impact (1-5) | Risk Score | Mitigation Strategy                              |
|--------------------------------------------------|-------------------|--------------|------------|--------------------------------------------------|
| Database crashes and data is lost                | 2                 | 5            | 10         | Daily backups, failover database                 |
| Unauthorized access to student grades            | 3                 | 5            | 15         | Implement login authentication and encryption    |
| Developer leaves the project mid way             | 2                 | 4            | 8          | Keep detailed documentation, use version control |
| Incorrect grade calculations due to bugs         | 3                 | 4            | 12         | Write unit tests for all calculation logic       |
| System is too slow with large number of students | 2                 | 3            | 6          | Optimize database queries, add pagination        |
| School loses internet connection                 | 3                 | 3            | 9          | Add offline mode or local data caching           |
| Project goes over budget                         | 2                 | 4            | 8          | Track expenses weekly, set budget alerts         |