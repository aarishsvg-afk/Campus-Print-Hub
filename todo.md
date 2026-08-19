# Project TODO

- [x] Define the premium visual system and responsive app shell
- [x] Add student and shopkeeper role separation with guarded navigation
- [x] Add print-order schema for documents, settings, add-ons, totals, payment state, referral code, and status
- [x] Add document upload and retained file metadata/storage flow for PDFs and images
- [x] Add student order configuration for colour mode, sides, copies, paper size, and add-ons
- [x] Add automatic pricing calculation and review-before-payment experience
- [x] Add payment confirmation step that places the order only after explicit confirmation
- [x] Generate unique referral/pickup code and expose it independently to student and shopkeeper
- [x] Add student order tracking for pending, printing, ready for pickup, and completed
- [x] Add shopkeeper dashboard with incoming order list and document preview
- [x] Add shopkeeper order status controls and pickup code verification
- [x] Add Vitest coverage for pricing, role boundaries, order placement, and pickup verification
- [x] Run typecheck, tests, and visual verification at desktop and mobile widths
- [x] Save final checkpoint and deliver project version

## Change history

- Initial scope captured from the user's detailed student print-order portal requirements.

- [x] Add an in-app shopkeeper document preview for images and PDFs
- [x] Add Vitest coverage for successful/failed order placement and pickup verification
- [x] Run mobile-width visual verification and fix any responsive issues

- [x] Add mocked successful order-placement coverage with paid state and generated pickup code
- [x] Add pickup verification success coverage and rejection for a matched but not-ready order

- [x] Add dedicated student dashboard overview with active order summary and quick order action
- [x] Add student dashboard stats, pickup-code spotlight, and recent order list
- [x] Verify student dashboard responsive layout and preserve shopkeeper-only view separation

- [x] Fix student dashboard verification test assertion for the actual generated pickup-code alphabet

- [x] Run desktop and mobile visual verification for the new student dashboard and fix any responsive issues found

- [x] Run authenticated desktop and mobile visual verification specifically on the student dashboard view

- [x] Add detailed print price list for colour, black-and-white, sides, paper sizes, and quantity tiers
- [x] Add richer print controls including page range, orientation, page-per-sheet, and collation
- [x] Add service add-ons for binding styles, lamination, file folder, pen, stapling, and delivery/pickup choice
- [x] Add student order notes and pickup timing preference
- [x] Add a visible student-facing price list and service information section
- [x] Show expanded order details and notes in the shopkeeper queue
- [x] Add tests for expanded pricing and configuration totals

- [x] Run desktop and mobile visual verification for the expanded price list and order configuration UI

- [x] Implement true quantity-tier pricing and show the tiers in the student-facing price list
- [x] Extend pricing tests for page-per-sheet, delivery, lamination, stapling, and all binding styles
- [x] Capture authenticated student screenshots of the expanded price list and order form at desktop and mobile widths

- [x] Save updated expanded-catalogue checkpoint and deliver the new version

- [x] Normalize pickup codes consistently before lookup and completion
- [x] Make invalid pickup-code errors clear and non-disruptive in the shopkeeper UI
- [x] Add regression tests for lower-case, whitespace, invalid, and already-completed pickup codes

- [x] Add a separate student login entry point and student dashboard route
- [x] Add a separate shopkeeper login entry point and shopkeeper dashboard route
- [x] Route authenticated users to the interface matching their role
- [x] Prevent students from accessing shopkeeper procedures and dashboard UI
- [x] Prevent shopkeepers from accessing student-only ordering views
- [x] Add role-login and access-boundary regression tests

- [x] Add explicit regression coverage for role-specific login intent and mismatch handling
- [x] Verify student and shopkeeper login entry pages at desktop and mobile widths

- [x] Add dedicated /student and /shopkeeper dashboard routes
- [x] Persist and consume selected login intent after OAuth to route users correctly
- [x] Add wrong-role login blocking and post-login intent regression coverage

- [x] Save corrected role-login and pickup-verification checkpoint and deliver the update

- [x] Add pickup verification coverage for leading/trailing and internal whitespace
- [x] Add pickup verification coverage for an already-completed order code
