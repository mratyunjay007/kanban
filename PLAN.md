# Kanban MVP Plan

## Phase 1: Project Scaffolding

- [ ] Create Next.js app in `frontend/` (TypeScript, Tailwind, App Router)
- [ ] Root `.gitignore` covering Node, Next.js, Playwright, OS files
- [ ] Configure brand color tokens in Tailwind
- [ ] Minimal README with run instructions

**Success criteria:** `npm run dev` starts without errors; color scheme tokens available.

## Phase 2: Core Board Implementation

- [ ] Data model: Board with 5 fixed columns, cards (title + details)
- [ ] Dummy data loaded on first render
- [ ] Board layout: header + 5 columns in a horizontal scroll/grid
- [ ] Rename column titles inline
- [ ] Add card form per column
- [ ] Delete card action
- [ ] Drag and drop cards between columns and within a column

**Success criteria:** All CRUD and DnD interactions work in the browser with dummy data visible on load.

## Phase 3: Unit Testing

- [ ] Vitest + React Testing Library setup
- [ ] Tests for board reducer/state helpers (move, add, delete, rename)
- [ ] Component tests for Column and Card rendering

**Success criteria:** `npm test` passes with meaningful coverage of state logic.

## Phase 4: Integration Testing

- [ ] Playwright configured against dev server
- [ ] E2E: board loads with dummy data
- [ ] E2E: add and delete a card
- [ ] E2E: rename a column
- [ ] E2E: drag card to another column

**Success criteria:** `npm run test:e2e` passes all scenarios.

## Phase 5: Polish and Delivery

- [ ] Refine UI spacing, typography, shadows, hover states
- [ ] Verify responsive layout
- [ ] Final test run; dev server running for user

**Success criteria:** Professional UI matching color scheme; all tests green; app ready at localhost.
