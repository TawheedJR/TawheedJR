## Hi, I'm Marawan

Backend engineer based in Cairo. I work mostly in Python/Django and Java/Spring Boot, and I care about clear APIs, solid tests and databases that protect their own data.

**Now:** building the backend of **Adem** at [Rubber Duck Labs](https://www.rubberducklabs.dev/) ([Instagram](https://www.instagram.com/rubberducklabsrdl/)), a bilingual (Arabic/English) app for applying to Egyptian universities. I work on sign-in and account security, the Criteria Match engine that checks a student's grades against university requirements, and the safeguards around them (rate limiting, append-only audit records). Django, Django Ninja, PostgreSQL, pytest, GitHub Actions.

### What I've shipped on Adem

59 merged PRs so far, every one reviewed, CI-gated and squash-merged, with the design choices recorded in a decision log.

- **Admissions matching engine.** A pure rules engine that checks a student's grades against each university's requirements across six curricula (Thanaweya Amma, IGCSE/A level, IB, American Diploma, French Bac and equivalency), with the requirement sets staff draft, approve and copy in the admin.
- **Sign-in and accounts.** Email verification, Google and Apple sign-in (including revoking Apple's token when an account is deleted), WhatsApp phone verification, and password change and reset that ends other devices' sessions right away.
- **Safeguards.** Rate limiting per student and per IP address on every endpoint, an audit log the database itself refuses to change, and account deletion that erases the student's data.
- **Applications and fees.** University intakes with their application fees, the supplemental questions staff set per intake, and starting, saving and deleting an application.
- **Tooling.** TypeScript types for the app generated from the OpenAPI schema and checked in CI, so the API and the app can't drift apart.

**Before:** OAuth2 and BPMN workflow services at Sumerge (Java, Quarkus, Kong Gateway, Activiti), and automation tooling at Outsourcing Skills (Python, Flask, Selenium).

**Education:** B.Sc. Computer Science and Engineering, German University in Cairo (2026). My graduation project used machine learning on 1,207 breast cancer samples to find key miRNA markers.

### Some of the Things I've built

- **[E-commerce platform with event-driven microservices](https://github.com/TawheedJR/ecommerce-event-driven-microservices).** In a team project I owned the user service: split it out of the monolith, published events over RabbitMQ with dead-letter queues, and talked to the other services through Feign clients with retries. Java, Spring Boot, RabbitMQ.
- **[miRNA biomarkers of breast cancer](https://github.com/TawheedJR/mirna-breast-cancer-biomarkers).** My graduation project: DESeq2 on 1,207 TCGA breast cancer samples finds 154 miRNAs that differ between tumor and normal tissue, and random forest, SVM and LASSO classifiers tell the two apart on a held-out test set. R, Bioconductor.

### What I use most

Java, Python, SQL · Spring Boot, Django, Quarkus · PostgreSQL, Redis, RabbitMQ · Docker, GitHub Actions, Azure DevOps · pytest, JUnit, Mockito

### Get in touch

[LinkedIn](https://www.linkedin.com/in/marwan-tawheed-5a5663232/) · [WhatsApp](https://wa.me/201098127051)
