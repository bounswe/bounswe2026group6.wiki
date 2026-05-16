# Prompt Log History

- Implement backend MVP aligned with our agreed project scope and define module boundaries for auth, profiles, help-requests, and location.
- Define backend API conventions for error format, status codes, and auth context so web and Android can consume endpoints consistently.
- Write profile module endpoints and suggest clean controller-service-validator separation for maintainability.
- Add profile patch endpoint validation rules and prevent invalid partial updates.
- Suggest unit and integration test structure for backend modules using Jest.
- Create DB-backed integration tests for profile flows and include authorization checks.
- Propose stable test folder hierarchy under `backend/tests` for long-term scalability.
- Improve Jest setup (global setup/teardown and environment handling) for reliable integration tests.
- Generate validator edge cases for profile, location, and help-request payloads.
- Add tests for malformed location payloads and missing hierarchy fields.

- Setup system infrastructure with Docker, database, and environment variables for MVP development flow.
- Suggest deployment approach for backend server and runtime management on EC2.
- Troubleshoot deployment failures caused by environment mismatch between local and production.
- Fix CI workflow bug and suggest safer ordering for lint, test, and deploy jobs.
- Improve GitHub Actions for backend/web PR validation and deployment reliability.
- Add Android APK pipeline support and fix release-action secret/config issues.
- Propose release synchronization strategy between `development` and `main` branches.
- Resolve branch sync conflicts while preserving CI/CD integrity.
- Stabilize web deploy workflow with PM2 recreate and health retries.

- Standardize DB migrations under backend and define local/prod migration workflow commands.
- Suggest idempotent migration strategy to prevent repeated-run failures in CI/deploy.
- Align migration execution in release process to reduce local/server drift.
- Verify migration behavior on EC2 after deploy and ensure schema compatibility.

- Replace static TR location tree with JSON-backed hierarchy and harden geocoder/tree behavior.
- Implement nearby gathering areas backend module with Overpass integration and GeoJSON-style response.
- Add provider failure handling and fallback behavior for gathering areas endpoint.
- Write integration tests for gathering areas provider success/failure scenarios.
- Implement active help-request visibility API for crisis map with filtering support.
- Add request-type/category filtering behavior to backend map endpoints.
- Validate query parameter parsing for multi-select filters and empty result states.

- Build admin-related backend/web functionality with guarded access and emergency overview support.
- Implement emergency history endpoint with filters, pagination, and response consistency.
- Split admin endpoints into dedicated module and add overview aggregation API.
- Add tests for admin controller/service flows and role-based access behavior.

- Diagnose API contract mismatches between backend and clients after cross-platform feature merges.
- Align backend response fields with web/mobile expectations for map and emergency flows.
- Review merge diffs for regression risk in help-request and location related code.
- Propose minimal-risk hotfix plan before final release.

- Troubleshoot production FCM notification configuration on EC2 backend.
- Validate Firebase service account wiring and runtime environment configuration.
- Confirm production notification readiness after deployment updates.

- Add/adjust backend tests for help-requests, availability, profiles, location, and admin modules.
- Add web E2E coverage support for admin dashboard, history, gathering areas, and map flows.
- Suggest manual verification checklist for demo-critical user flows across web/mobile/backend.
- Verify final release behavior for map loading, filtering, location updates, and emergency state flows.

- Draft and refine milestone documentation with clear responsibilities, contributions, and evidence structure.
- Improve non-code documentation quality for meeting reports, data strategy, and submission readiness.
- Format PR/issue evidence lists for evaluator readability and strict rubric compliance.
- Prepare AI transparency wording that states AI-assisted workflow while keeping final ownership on me.

- Rewrite contribution sections to reflect backend/devops primary ownership with cross-platform support.
- Improve conflict-resolution summary using concrete branch sync, CI fix, and migration examples.
- Convert testing evidence into PR-based and file-based sections with clickable GitHub links.
- Ensure final contribution text stays factual, concise, and consistent with milestone scope.

- Review final document for duplicated claims and tighten impact statements.
- Reorder sections for better evaluator flow: responsibilities, contributions, significant issues, PR evidence, testing, additional info.
- Final pass for grammar, consistency, and evidence-link completeness before submission.
- Implement backend route-level validation middleware for profile patch endpoints and ensure consistent 400 response schema.
- Refactor profile controller methods to delegate all business logic to service layer and keep controllers thin.
- Add unit tests for profile service update logic covering nullable fields, empty strings, and illegal enum values.
- Add integration tests for profile GET/PATCH endpoints with authenticated and unauthenticated scenarios.
- Define reusable error factory for backend modules so all routes return unified error payloads.
- Add auth-context typing strategy for request object and enforce null-safe access in controllers.
- Review backend API naming conventions to keep endpoints and DTO fields predictable for frontend/mobile teams.
- Implement request payload sanitizer utility for trimming strings and normalizing optional values.
- Add tests for sanitizer behavior in mixed UTF-8 and ASCII inputs.

- Build test helper utilities to seed users, tokens, and related records for integration suites.
- Create deterministic test data factory for help-request states (waiting, assigned, completed).
- Add integration tests for assignment transitions and guard invalid state changes.
- Add validation tests for help-request urgency/priority metadata constraints.
- Implement controller tests to ensure errors do not leak internal stack traces.
- Refactor repeated assertion logic into shared test matchers.
- Improve Jest execution speed by separating unit and integration scripts.
- Add explicit CI test command matrix for backend unit vs integration workflows.

- Setup Docker Compose services for backend + database and ensure local parity with CI environment.
- Add environment documentation for local development variables and default fallbacks.
- Implement health endpoint checks used by deployment workflow post-start verification.
- Fix deployment race condition where service starts before migrations finish.
- Add migration step gating in deploy workflow so app boot waits for successful schema update.
- Introduce retry logic for startup health probe with bounded timeout.
- Diagnose PM2 restart loops and suggest log-driven root cause analysis steps.
- Update deployment script to avoid stale build artifacts between releases.
- Validate Nginx reverse proxy settings for API base path consistency.

- Implement GitHub Actions backend CI for PRs with lint, test, and build checks.
- Fix failing action due to secret mapping mismatch in release workflow.
- Add guard conditions to prevent unintended deploy on non-release branches.
- Improve branch-sync release process to reduce conflicts between development and main.
- Create release merge checklist covering migrations, smoke tests, and rollback readiness.
- Add explicit workflow step comments for easier team maintenance.
- Review failed CI logs and propose minimal patch to restore green status quickly.

- Standardize migration file placement under backend module and align execution scripts.
- Add local/prod migration command documentation and usage examples.
- Implement idempotent migration approach for safe reruns in CI and production.
- Validate migration history consistency across local, staging-like, and production servers.
- Add migration-related tests where applicable to catch schema assumptions.
- Troubleshoot migration failure caused by existing data constraints and patch migration safely.

- Implement location tree API based on JSON datasets and remove hardcoded static structures.
- Harden geocoder behavior when provider misses district/neighborhood information.
- Add graceful fallback for incomplete location hierarchy to keep client UX stable.
- Add tests for location-tree unavailable/provider-failure behavior.
- Implement nearby gathering areas endpoint using Overpass query and geometry parsing.
- Transform provider response into stable client-facing map format.
- Add integration tests for Overpass success, timeout, and malformed response handling.
- Optimize gathering-area category metadata exposure for frontend/mobile filter UI.
- Validate category filter combinations and ensure deterministic response ordering.

- Implement active help-request map visibility API for public crisis map use case.
- Add filter parsing for request type and category with safe defaults.
- Ensure backend filtering stays compatible with both web and Android map flows.
- Add tests for map API with no matches, invalid filters, and mixed valid filters.
- Refactor map response metadata for better legend and selection synchronization.

- Implement admin dashboard backend support with guarded access control.
- Add emergency overview API aggregation logic grouped by status/region/category.
- Split admin endpoints into dedicated module for maintainability.
- Implement emergency history endpoint with pagination and filter support.
- Add admin integration tests for permissions, query filters, and pagination boundaries.
- Add service-level tests for emergency statistics calculation accuracy.
- Improve admin API response shapes to reduce frontend transformation complexity.

- Review API contract drift after parallel feature merges and align field names.
- Patch backend responses to preserve backward compatibility for older mobile builds.
- Add compatibility tests for old/new client payload shapes.
- Resolve issue where mobile expected numeric IDs but backend returned strings.
- Propose serialization strategy to keep identifiers consistent across endpoints.

- Investigate production FCM notification failure on EC2 runtime.
- Validate Firebase service account file path and permission configuration.
- Ensure backend boot fails fast when critical notification env vars are missing.
- Add diagnostics logging around notification dispatch pipeline.
- Verify end-to-end notification enablement after deployment fix.

- Add web-facing support for help-request map endpoint parity with Android.
- Validate map marker data contracts and ensure lat/lng precision consistency.
- Fix edge cases in map viewport-based data refresh logic.
- Propose server-side throttling strategy for repeated map refresh calls.

- Implement regression fixes for overflow/scroll issues affecting key screens.
- Add UI-level checks in web E2E specs for notification/admin/map flows.
- Improve onboarding and branding related flow consistency without breaking existing behavior.
- Verify cross-platform changes do not regress backend request validation.

- Implement branch sync PRs and resolve conflicts in workflow files safely.
- Preserve CI stability while merging release-critical hotfixes.
- Reconcile concurrent changes touching deployment scripts and env docs.
- Add notes to PR descriptions clarifying conflict resolution decisions.

- Review teammate PR for advanced request matching and identify validation gaps.
- Suggest backend test additions before approving matching-related changes.
- Review PR for Android map picker integration and verify backend endpoint expectations.
- Review PR for Android CI workflow and propose cache/performance tweaks.
- Review PR for offline safety check-in and check API-side assumptions.

- Draft clearer issue acceptance criteria before implementation starts.
- Convert broad feature requests into technical subtasks with measurable done criteria.
- Document data strategy decisions that affect API design and migration planning.
- Write meeting reports that capture engineering decisions and ownership handoffs.
- Improve release submission docs with reproducible setup instructions.

- Build contribution section drafts with evidence-backed claims only.
- Rephrase responsibilities to emphasize backend/devops primary ownership.
- Map significant issues to concrete PR evidence links.
- Summarize conflict resolution using branch sync, CI, and migration examples.
- Build testing evidence section with both PR-based and file-based traceability.
- Convert local test file list into clickable GitHub links for evaluators.

- Produce concise non-code issue explanations tied to delivery impact.
- Ensure strict top-3 significant issues per category rule is followed.
- Keep contribution narrative first-person and technically specific.
- Remove inflated wording and keep statements auditable against repo history.

- Add fallback strategy for provider outages in location-dependent endpoints.
- Implement response-level flags to indicate partial provider data.
- Add client-safe defaults when optional backend fields are unavailable.
- Test behavior for null/undefined optional fields in serialized responses.

- Add unit tests for auth validator with malformed email/password payloads.
- Add integration tests for login throttling and invalid credential cases.
- Verify error code consistency across auth failure paths.
- Ensure 401 vs 403 semantics are applied consistently in protected routes.

- Implement endpoint for category metadata expansion used by gathering areas UI.
- Add coverage for metadata shape stability and unknown category handling.
- Refactor map filter parser into shared helper used by multiple routes.
- Add tests for helper parser precedence and duplicate values.

- Validate release branch against final migration state before tagging.
- Confirm no pending schema diff between local and production before final deploy.
- Run manual smoke checks for profile, map, help-request, and admin routes.
- Log final verification results and attach concise release note summary.

- Improve readability of long PR list by keeping title style consistent.
- Normalize PR descriptions to "problem / approach / validation / risk" structure.
- Add summary lines for review PRs to show what I validated before approval.
- Keep authored vs reviewed PR separation clear in final document.

- Add explanation for why migration workflow was critical to release stability.
- Connect CI fixes directly to reduced release-blocking incidents.
- Describe how admin/dashboard work supported demo-critical emergency monitoring.
- Explain how map/location backend changes enabled cross-platform feature parity.
