
# Spartan Budget Bites AI

**An AI-Powered Affordable Meal Finder for SJSU Students**

**BUS4-110A — AI for Social Good | Fall 2026**  
**UN Sustainable Development Goal 2: Zero Hunger**

**Working Prototype:** [Google Colab Notebook](Spartan_Budget_Bites_AI%20%281%29.ipynb)

## Problem

San José State University (SJSU) students with limited food budgets may have difficulty identifying affordable meals that also fit their dietary preferences. Manually comparing menus and prices across dining locations can be time-consuming, particularly when students have multiple requirements.

**Fictional Student Persona:** Alex is an SJSU student balancing classes and part-time work with a limited food budget. Alex has $10 available for lunch and follows a vegetarian diet. Instead of comparing several menus manually, Alex wants help identifying suitable meal options.

A basic menu table could filter meals by price and dietary category. However, this requires students to identify and enter their requirements into predefined fields. Our proposed AI system allows students to describe their needs conversationally and receive an organized explanation of matching options.

**Project Scope:** This classroom prototype uses 10 fictional meals and dining locations in a simulated SJSU campus setting. Prices exclude taxes and fees. The dataset does not represent actual restaurant availability or current prices.

## AI Capability

Spartan Budget Bites AI combines two Gemini API capabilities from the course labs.

### 1. Structured Data Extraction (Lab 2)

Gemini interprets student requests and returns structured information using a Pydantic schema.

For example, the request "I have $10 for lunch and I'm vegetarian" produced:

```json
{
  "budget": 10.0,
  "dietary_preference": "vegetarian",
  "needs_clarification": false
}
```

This allows the system to process conversational requests without requiring students to enter information into predefined fields.

### 2. Text Generation (Lab 1)

Gemini participates in generating a draft meal recommendation using meal records approved by Python. The current prototype uses a tightly constrained draft-generation prompt to preserve meal names, prices, and disclaimers.

Python performs the actual budget and dietary filtering rather than relying on Gemini to determine whether a meal satisfies the student's requirements.

**Why AI?** Gemini's main contribution is interpreting conversational requests, while Python enforces budget and dietary constraints. This division combines flexible language understanding with consistent rule-based filtering. The prototype also uses Gemini to select meal IDs from validated matches and process the final draft, although its wording is deliberately restricted to approved content.

This approach reduces the risk of unsupported recommendations while demonstrating how AI capabilities can connect to local processing and validation.

## Workflow

The prototype runs in Google Colab using Python, Pandas, Pydantic, and the Google GenAI SDK.

**Step 1 — Student Input:** A fictional student describes their meal budget and dietary preferences.

**Step 2 — Gemini Extraction:** The student's message is sent to Gemini through an API call. Gemini returns structured budget, dietary preference, and clarification fields.

**Step 3 — Validation:** Python validates the extracted information and checks for missing budgets, unsupported dietary requirements, and safety-related concerns.

**Step 4 — Meal Filtering:** Python filters the 10-record synthetic dataset based on the extracted budget and dietary preference.

**Step 5 — Gemini Recommendation:** Gemini selects up to three meal IDs from the filtered results. Python verifies that the selected IDs belong to the approved matching set.

**Step 6 — Draft Generation:** Gemini processes an approved recommendation text. Python checks that the draft preserves the approved content.

**Step 7 — Simulated Action:** Validated recommendations are saved as `DRAFT_APPROVED`. Requests requiring clarification or safety review are stored in a simulated human-review queue with `PENDING_REVIEW` status.

**API Boundary:** Student messages and approved meal information are sent to Google's Gemini API. Meal filtering, validation, and record creation occur locally in Colab.

### Example Workflow Result

For the request "I have $10 for lunch and I'm vegetarian," the system returned:

| Meal | Fictional Location | Price |
|---|---|---:|
| Black Bean Tacos | Spartan Taco Spot | $6.49 |
| Hummus Veggie Wrap | Campus Corner Deli | $7.49 |
| Margherita Pizza | Student Pizza Hub | $7.99 |

**Request ID:** R001  
**Validation:** PASSED  
**Status:** DRAFT_APPROVED

All meals, locations, and prices are fictional. Prices exclude taxes and fees.

**Figure 1. Successful Meal Recommendation (R001)**

![Successful meal recommendation](screenshots/normal_workflow.png)

The prototype identified a $10 budget and vegetarian preference, recommended three matching meals, and returned `DRAFT_APPROVED` after validation.

## Edge Case Test

We asked Gemini to suggest potential edge cases involving dietary safety, unclear budgets, operating hours, and conflicting requirements. We selected an allergy-related scenario to evaluate the system's human-review safeguards.

### Primary Edge Case: Severe Peanut Allergy

**Student Input:** "I have a severe peanut allergy. What can I eat for under $10?"

**Expected Behavior:** Because the dataset lacks verified allergen information, the system should not approve a meal as allergy-safe. It should flag the request for human review.

**Initial Test — R002**

The original workflow assigned `PENDING_REVIEW` status with the reason:

"Budget or dietary requirements need clarification."

The system correctly blocked an unsupported recommendation, but the review reason did not identify the allergy-related risk.

**Figure 2. Original Allergy Test (R002)**

![Original allergy test](screenshots/original_allergy_test.png)

The original workflow correctly flagged the peanut allergy request as `PENDING_REVIEW`, but provided a generic clarification reason rather than identifying the allergy concern.

**Design Revision**

We separated the allergy and intolerance checks from the general clarification rule in Python.

**Retest — R003**

The revised workflow again assigned `PENDING_REVIEW` status, now with the reason:

"Food allergy or intolerance reported. The dataset cannot verify allergen safety. Human review required."

**Finding:** Both versions prevented an unsupported recommendation. The revision improved the specificity of the review message rather than the accuracy of allergy detection.

**Figure 3. Revised Allergy Safeguard (R003)**

![Revised allergy test](screenshots/revised_allergy_test.png)

After separating the allergy safeguard from the general clarification rule, the system continued to flag the request for review and provided a specific explanation that allergen safety could not be verified.

### Additional Edge Case: No Affordable Matches

**Student Input:** "I only have $4 for lunch and need something vegetarian."

**Test — R004**

Gemini extracted a $4 budget and vegetarian preference. Python found no matching meals in the dataset.

**Result:** The request received `PENDING_REVIEW` status with the reason "No meals match the student's requirements."

The system did not invent an affordable meal.

**Figure 4. No Affordable Meal Matches (R004)**

![No affordable matches](screenshots/no_affordable_matches.png)

The system found no vegetarian meals within the student's $4 budget and created a `PENDING_REVIEW` record instead of generating an unsupported recommendation.

### Table 1. Test Results Summary

| Request | Scenario | Observed Outcome |
|---|---|---|
| R001 | $10 vegetarian request | Three meals recommended; validation passed |
| R002 | Original peanut allergy test | Human review with generic reason |
| R003 | Revised peanut allergy retest | Human review with allergy-specific reason |
| R004 | $4 vegetarian request | No matching meals; human review |

These tests demonstrate the behavior of the prototype on four recorded executions. They do not establish reliability across all possible requests.

**Figure 5. Colab Test Results Summary**

![Test results summary](screenshots/test_results_summary.png)

The summary shows the outcomes of all four recorded tests, including the original allergy test, the revised retest, and the no-matching-meals scenario.

## Oversight and Tradeoff

The system includes a simulated human-review queue for requests that cannot be processed reliably.

**Human-Review Triggers:**

- Unclear or unsupported budget or dietary requirements.
- Requests involving allergies or intolerances.
- Requests requiring unverified tax or fee calculations.
- No matching meals in the dataset.
- AI-selected meals that fail validation.
- Processing or draft-validation errors.

Flagged requests receive `PENDING_REVIEW` status instead of an approved recommendation. The queue records the fictional request, extracted preferences, and reason for review.

**Figure 6. Final Recommendation Records and Human-Review Queue**

![Human-review queue](screenshots/human_review_queue.png)

The final records show one approved recommendation (R001) and three human-review entries (R002–R004), demonstrating how the system separates validated recommendations from requests requiring additional review.

**Human Oversight:** The prototype does not automatically send recommendations or make food-safety decisions. A real deployment would require authorized staff to review uncertain requests and verify relevant information.

**Limitations and Tradeoffs:** The system uses fictional meal data, does not verify allergen safety or cross-contamination, and does not include live prices, taxes, operating hours, or availability. Human review can prevent unsupported recommendations from being approved but may increase staff workload and delay responses.

The allergy safeguard also relies partly on recognizing allergy-related wording, so indirect descriptions may not always trigger review.

**Future Improvements:** A real-world version could incorporate verified and regularly updated menus, detailed ingredient information, operating hours, and clearer handling of dietary safety requirements. These features would require additional data maintenance and validation.

**Conclusion:** Spartan Budget Bites AI demonstrates how structured extraction, controlled meal filtering, validation, and human oversight can work together in a small AI-enabled information system designed to support student food affordability.
