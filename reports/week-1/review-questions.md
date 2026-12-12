# Audit 1 — Review Questions

**Developer:** mdmonjurulislam2071

## 1. Pick your best bug report. Walk through exactly how you confirmed it was reproducible, and how you ruled out it being expected behaviour.

**Selected bug:** [BUG-30-01](bugs/BUG-30-01.md) — *Missing question stems and item labels on Mock Test 1 Listening Q9, Q10, and Part 2 Q11*.

- **How I confirmed reproducibility:** I opened Mock Test 1 Listening first in full-exam mode (`/mock-tests/1/listening?flow=full`) on Desktop (`1280x800`) and then in standalone mode (`/mock-tests/1/listening`) on Mobile (`375x812`). On both viewports and in both URL flows, Part 1 Questions 9–10 rendered without any prompt label above the text input, and Part 2 Question 11 rendered options A–G with an empty drop slot `11` and no item description.
- **How I ruled out expected behaviour:** Questions 1–8 in the exact same Part 1 form all display clear stems (`Resident name:`, `Collection point for glass:`, etc.), and IELTS Listening Part 2 matching questions require a list of numbered prompts/items to match against options A–G. Without those stems, a learner literally cannot know what information to extract from the audio for Q9, Q10, or Q11.

*(Secondary verification example: For [BUG-28-01](bugs/BUG-28-01.md), I tested the exact `Flip -> Bangla -> Got it ✓` action both signed out (`19` unhandled promise errors) and signed in (`0` errors, card advances cleanly), proving the console error storm was an unhandled unauthenticated state rather than normal behaviour.)*

## 2. What's the difference between something you'd file as a bug and something you'd file as a product improvement? Give one example of each.

- **Bug:** A defect where existing functionality, content, layout, or accessibility fails to work as intended or breaks user expectations/contracts.
  - *Example:* On `/mock-tests/1/listening`, Part 1 Q9–Q10 and Part 2 Q11 have missing question prompts ([BUG-30-01](bugs/BUG-30-01.md)), or on `/study/flashcards/education_learning`, the flipped definition text is clipped off at the top ([BUG-24-01](bugs/BUG-24-01.md)).
- **Product improvement:** Something that technically works as coded, with no broken state or crash, yet makes the learner experience slower, less clear, or less cohesive.
  - *Example:* `/practice` currently lists all 37 practice sets in one long uncategorized list without skill/category filter tabs (noted in Section 3 & Section 8 of [product-assessment.md](product-assessment.md)), or Desktop's signed-in header lacking a direct `Dashboard` link and profile menu.

## 3. What did you test on mobile that you wouldn't have thought to test on desktop alone?

1. **Bottom-sheet modal vs. fixed bottom navigation bar layering:** Testing `"Sign in to continue"` on `/fundamentals/vocabulary/education_learning` at `375x812` revealed a ~4–5px gap under the bottom sheet exposing sliced labels from the fixed mobile bottom nav ([BUG-28-02](bugs/BUG-28-02.md))—a mobile-only shell interaction that does not exist on desktop.
2. **Pre-hydration mobile bottom nav flash & navigation parity:** On mobile, the bottom navigation bar briefly showed signed-out links (`Home -> /`, `Sign in -> /login`) before hydrating to `/dashboard` and `/profile`, and `Community` was missing from the mobile menu entirely.
3. **Full-viewport tabbed player vs. desktop split-pane layout:** Testing Mock Tests on mobile (`375x812`) showed that mobile's tabbed exam player hides the global marketing footer and gives clean full-screen room for reading/writing—which immediately highlighted why desktop's split-pane felt so cramped (`~210px` tall) with the global footer still visible ([BUG-31-01](bugs/BUG-31-01.md)).
4. **Match quiz vertical stacking & title truncation:** On `375x812`, Match mode required scrolling between stacked words and meanings, and mobile player headers truncated test names (`Reading Practic...`, `Writing Practic...`).
