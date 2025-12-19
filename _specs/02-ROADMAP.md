# EXECUTION ROADMAP

- **Project Phases:** The project will be executed in four main phases: Setup, Backend Development, Frontend Development, and Integration & Testing.
- **Requirements Reference:** Each task is directly linked to the requirements specified in the `00-ARCHITECTURE.md` and `01-CONTRACTS.md` documents.
- **Updates:** This roadmap is subject to updates based on project needs and discoveries during development.
- **Completion Criteria:** Each task must be marked as complete only after successful implementation and verification against the defined requirements.

## Phase 1: Environment Setup (Infrastructure)
- [ ] **T1.1:** Initialize a Node.js and TypeScript project in the `/server` directory.
- [ ] **T1.2:** Install dependencies: `express`, `zod`, `cors`, `dotenv`, and `typescript` (dev).
- [ ] **T1.3:** Create a modular folder structure as defined in `00-ARCHITECTURE.md`.
- [ ] **T1.4:** Configure `server/src/index.ts` to serve static files from the `/public` directory.

## Phase 2: "Leads" Module Development (Backend)
- [ ] **T2.1:** Create `leads.schema.ts` with the Zod contract defined in `01-CONTRACTS.md`.
- [ ] **T2.2:** Create `leads.controller.ts` to handle the logic for receiving and "storing" data.
- [ ] **T2.3:** Create `leads.routes.ts` and attach it to the main Express router.
- [ ] **T2.4:** Implement the Global Error Middleware in `shared/middleware/error.handler.ts`. (Reference: REQ-03, REQ-04).

## Phase 3: Frontend Development (Design System)
- [ ] **T3.1:** Create `public/assets/css/styles.css` implementing all Design Tokens (Colors, Inter Fonts, 4px Scale).
- [ ] **T3.2:** Build a semantic `index.html` with accessible labels and a centered container.
- [ ] **T3.3:** Implement `public/assets/js/main.js` to manage form state (Loading, Errors, Success). (Reference: REQ-UX-01, REQ-UX-02, REQ-UX-03).

## Phase 4: Integration & Testing (Finalization)
- [ ] **T4.1:** Validate end-to-end integration (Front -> Back).
- [ ] **T4.2:** Ensure the "Submit" button follows the 0.2s transition design.
- [ ] **T4.3:** Perform responsiveness testing (Mobile First).
