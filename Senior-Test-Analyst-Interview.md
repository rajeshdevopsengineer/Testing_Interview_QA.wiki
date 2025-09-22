
---

## 1) What are the main phases of the **Software Testing Life Cycle (STLC)**?

**Explanation (phases & purpose)**

1. **Requirement Analysis** — review BRD/FSD, identify testable requirements, note ambiguities/risks.
2. **Test Planning** — create Test Plan: scope, approach, resources, schedule, tools, entry/exit criteria, risks.
3. **Test Design / Test Case Development** — write test scenarios, detailed test cases, prepare test data, map to requirements (RTM).
4. **Test Environment Setup** — provision and validate environments (DB, services, networks, test data, mock services).
5. **Test Execution** — run tests (functional, integration, regression, etc.), log defects, retest fixes.
6. **Defect Reporting & Tracking** — raise defects, triage, track through lifecycle to closure.
7. **Test Cycle Closure / Reporting** — produce test summary, metrics, lessons learned, sign-off.

**Hands-on example — Insurance claim portal rollout**

* *Requirement Analysis:* Read claim lifecycle doc; flag missing retry behavior for failed payments.
* *Test Plan:* Decide SIT+UAT, performance tests for peak claims (batch 10k), environments needed (Dev, QA, UAT, Pre-Prod), two testers + one automation resource.
* *Test Design:* Create E2E scenarios (submit claim → adjudicate → payout) and 150 detailed test cases; map to requirements in ALM.
* *Environment:* Provision test DB with masked policyholders, mock third-party payment and fraud services.
* *Execution:* Run SIT testcases; log defects in JIRA; run regression after each sprint.
* *Closure:* Produce pass/fail stats, outstanding risks, sign-off from business.

---

## 2) What is the difference between a **test plan** and a **test strategy**?

**Explanation**

* **Test Strategy** — *high-level*, project-portfolio or program level. Defines *how* testing will be approached across releases: testing types to be used, tool choices, automation approach, test data strategy, quality goals, standards. It’s often reusable across projects.
* **Test Plan** — *project/release specific*. Contains scope, features to test, resources, schedule, entry/exit criteria, environment details, pass/fail criteria, risks and mitigation, deliverables, and detailed assignments.

**Hands-on example — Core banking migration**

* *Test Strategy:* “Shift-left, automated regression for core transactions; contract testing for APIs; nightly CI runs; performance testing threshold 2s per transaction.”
* *Test Plan (Release X):* “Test Team A will execute 500 functional cases in QA from 01–10 Oct; Pre-prod regression run 11–12 Oct; entry: data migration completed; exit: all P0/P1 fixed and signed off by PM.”
  **Why both matter:** Strategy gives consistent quality approach across programs; plan operationalizes it for the current release.

---

## 3) Explain the importance of a **Requirement Traceability Matrix (RTM)**.

**Explanation**
RTM maps requirements → test cases → defects → test results. Key benefits:

* **Ensures coverage** (no requirement left untested).
* **Shows gaps** early (missing test cases for new/changed requirements).
* **Supports impact analysis** when a requirement changes.
* **Auditable evidence** for compliance/regulatory projects.
* **Facilitates reporting**: percentage of requirements tested/passed/failed.

**Hands-on example — small RTM excerpt (insurance)**

| Req ID |                       Requirement | Test Case IDs  |              Test Status | Defect IDs |
| ------ | --------------------------------: | -------------- | -----------------------: | ---------- |
| RQ-101 | Policy creation must save nominee | TC-101, TC-102 | TC-101 Pass, TC-102 Fail | DEF-21     |
| RQ-102 |   Premium due reminders via email | TC-110         |             Not Executed | —          |

Maintain RTM in ALM/JIRA (link requirement → testcase) so a change request triggers updates in RTM automatically.

---

## 4) What is the difference between **verification and validation** in testing?

**Explanation**

* **Verification (“Are we building the product right?”)** — static activities: reviews, walkthroughs, inspections, design/code review, unit tests to confirm deliverables meet specified requirements. Performed early.
* **Validation (“Are we building the right product?”)** — dynamic activities: executing the system (functional tests, UAT) to confirm the product meets business needs and user expectations.

**Hands-on example — new policy workflow**

* *Verification:* Review FSD for premium calculation formula, walkthrough with business to confirm requirements. Code peer review of premium calculation module.
* *Validation:* Execute testcases where policy created, premium calculated, invoice generated; run UAT with business to verify business rules (e.g., grace period behavior).

---

## 5) What are **positive and negative test cases**? Give examples.

**Explanation**

* **Positive test cases (happy path):** Verify system behaves as expected with valid/normal inputs.
* **Negative test cases:** Verify system handles invalid, unexpected, boundary or malicious inputs gracefully (error messages, no crashes, security/validation enforcement).

**Hands-on examples — policy creation**

* *Positive:* CreatePolicy\_TC1 — Enter valid customer details, product code, coverage amount = \$100k → Expect: Policy saved, policy number generated, premium calculated correctly.
* *Negative:* CreatePolicy\_TC2 — Enter DOB in future → Expect: UI shows validation error “DOB cannot be future date”; no record created.
* *Negative security:* Submit excessively long string in name field → Expect: Input truncated/validation error, no SQL injection vulnerability.

---

## 6) Define **test scenario** vs **test case** with examples.

**Explanation**

* **Test scenario:** High-level objective or flow to be tested (what to test). Useful for coverage planning and exploratory testing.
* **Test case:** Detailed, stepwise instructions to execute a single test, with preconditions, test data, steps, expected result and postconditions.

**Hands-on example — claims module**

* *Test scenario:* “Submit a claim and verify settlement and notification.”
* *Related test cases:*

  * TC-001: Login as policyholder → Submit claim with valid documents → Expect claim ID and status ‘Submitted’.
  * TC-002: Claim adjudication → Approve claim by adjuster → Expect settlement amount calculated and payment scheduled.
  * TC-003: Notification verification → Policyholder receives email on submission and payment.

Scenarios group multiple test cases into logical end-to-end flows.

---

## 7) What are the characteristics of a **good test case**?

**Explanation — key attributes**
A good test case should be:

* **Clear & unambiguous** — anyone can execute it.
* **Traceable** — linked to a requirement (RTM).
* **Independent / atomic** — can run standalone where possible.
* **Reusable & maintainable** — minimal hard-coded data, parameterized.
* **Complete** — includes preconditions, test data, steps, expected result, cleanup.
* **Prioritized** — marked as High/Medium/Low.
* **Estimated** — time estimate to execute.
* **Pass/Fail criteria** — explicit expected result.

**Hands-on example — test case template filled**

* **TC ID:** TC-120
* **Title:** Verify premium calculation for 30-year term life policy
* **Precondition:** Customer exists with ID C123; product TL-30 active.
* **Steps:** 1) Login as agent; 2) Create application with DOB 1995-01-01, coverage 1,000,000; 3) Submit.
* **Expected Result:** Premium = \$X (calc formula: base*ageFactor*sumAssured).
* **Priority:** High; **Estimate:** 20 minutes.

---

## 8) Explain **smoke testing** vs **sanity testing** with real-world examples.

**Explanation**

* **Smoke testing:** Shallow, broad tests executed after a new build to check whether the critical functionalities work and the build is stable enough for deeper testing. (“Is the build testable?”)
* **Sanity testing:** Narrow, focused tests after minor changes or bug fixes to verify that specific functionality actually works — sanity checks that recent changes didn’t break key behavior.

**Hands-on examples — web insurance portal**

* *Smoke test (after nightly build):* Launch app → Login → Navigate to Dashboard → Search policy → Open claim submission page. If these pass, deeper regression continues.
* *Sanity test (after bug fix in premium calculation):* Run test cases that exercise premium calculation with sample inputs and one related screen (billing) — confirm fix and no regressions in adjacent functions.

---

## 9) What are **entry criteria** and **exit criteria** in testing?

**Explanation**

* **Entry criteria:** Conditions that must be met before testing starts (e.g., requirements sign-off, test cases prepared, environment ready, build deployed).
* **Exit criteria:** Conditions that must be met before testing is considered complete (e.g., all critical defects fixed/verified, coverage targets met, test cases executed, stakeholders sign-off).

**Hands-on example — SIT cycle**

* *Entry criteria for SIT:* Dev build deployed to QA; smoke tests pass; test data loaded; test team ready.
* *Exit criteria for SIT:* All P0 defects closed; P1 defects either closed or deferred with risk accepted; regression pass rate ≥ 95%; SIT report submitted and approved.

---

## 10) What is the purpose of **test coverage**? How do you measure it?

**Explanation**
**Purpose:** Ensure that all intended functionality/requirements/code paths are tested so risk of undetected defects is minimized.
**Measurement types & metrics:**

* **Requirement coverage:** % of requirements mapped to/executed testcases.
* **Test case execution coverage:** % of planned testcases executed.
* **Feature coverage:** % of features covered by tests.
* **Code coverage (white-box):** % of code lines/branches/paths executed during tests (via tools).
* **Risk coverage:** Mapping high-risk areas to corresponding test weight.

**Hands-on example — measuring requirement coverage**
If there are 120 functional requirements and 110 have at least one mapped test case: Requirement Coverage = (110 / 120) \* 100 = 91.7%. (Use ALM or JIRA traceability to compute this report.)
Also track *passed coverage* (requirements with all testcases passed) vs *tested coverage* (executed but failed).

---

## 11) Explain the concept of **test estimation**. What are common estimation techniques?

**Explanation**
Test estimation predicts effort, duration and resources for testing. Good estimation helps project planning and delivery commitments.

**Common techniques**

* **Expert judgment / Analogous estimation:** Use past similar projects to estimate.
* **Bottom-up / Work Breakdown (WBS):** Estimate at testcase/task level and sum up.
* **Three-point / PERT:** Use optimistic (O), most likely (M), pessimistic (P) estimates; estimate = (O + 4M + P)/6.
* **Test point analysis:** Use weighted factors for test types and complexity.
* **Use-case based:** Estimate per use case complexity.

**Hands-on example — simple bottom-up**
Project has 200 test cases. Team historical data: average 0.5 hr to design each test case, 0.75 hr to execute, and 0.25 hr for defect retest per fail (assume 15% fail rate).

* Design: 200 × 0.5 = 100 hr
* Execution: 200 × 0.75 = 150 hr
* Retest: 200 × 0.15 × 0.25 = 7.5 hr
  **Total ≈ 257.5 person-hours.** (Then add buffer for environment/setup/meetings \~10–15%.)

---

## 12) How do you differentiate between **severity** and **priority** of a defect?

**Explanation**

* **Severity:** Technical impact of the defect on the system (how bad the bug is). Examples: Critical, Major, Minor, Trivial. Determined by tester based on functionality impact.
* **Priority:** Business urgency to fix the defect (how soon it should be fixed). Examples: High, Medium, Low. Assigned by product owner/stakeholder in collaboration with QA.

**Hands-on examples**

* *High severity, High priority:* Payment gateway failure causing transactions to fail — must fix immediately.
* *High severity, Low priority:* Complex reporting calculation error that affects non-critical historical reports — severe but could be scheduled for next patch.
* *Low severity, High priority:* Typo in the new marketing banner on the homepage — minor but business wants immediate fix.

**Process note:** In triage, both are considered; sometimes business urgency (priority) overrides severity for scheduling.

---

## 13) What is **defect life cycle**? Walk through all its states.

**Explanation & common states**
A defect lifecycle tracks a bug from discovery to closure. Typical states:

1. **New / Open** — defect logged.
2. **Triaged / Assigned** — prioritized and assigned to developer.
3. **In Progress / Fixing** — developer works on a fix.
4. **Fixed / Resolved** — fix delivered by developer.
5. **Retest / Ready for Test** — QA re-executes the test.
6. **Verified** — QA confirms fix works.
7. **Closed** — defect permanently fixed and accepted.
8. **Reopened** — if defect persists after verification.
   Other states: **Deferred**, **Duplicate**, **Rejected** (as Not a Bug / Won’t Fix).

**Hands-on example — flow for a claim UI bug**

* QA logs DEF-101 (New).
* Triaged and severity/priority set; assigned to Dev (Assigned).
* Dev fixes JS error and marks as Fixed.
* QA retests the scenario; if passes QA marks Verified → Closed.
* If failing, QA sets Reopened and cycle continues.

---

## 14) Explain **black-box testing** vs **white-box testing**.

**Explanation**

* **Black-box testing:** Test based on requirements/functional specs without knowledge of internal code. Focus: inputs → outputs (functional testing, system testing, UAT).
* **White-box testing:** Test with knowledge of internal implementation (unit testing, code coverage, path testing). Focus: internal logic, branches, conditions, data flow.

**Hands-on examples**

* *Black-box:* Test end-to-end claim submission flow — submit claim, verify DB entry and status transition.
* *White-box:* Developer writes unit tests for premium calculation function to cover branch logic (age < 40, age ≥ 40, discounts applied). Use code coverage tools to ensure branches covered.

**Grey-box:** mix of both — tester knows some architecture (e.g., DB schema) to design more effective tests for integration.

---

## 15) What are the benefits and limitations of **manual testing** compared to automation?

**Explanation**

**Manual testing — benefits**

* Great for **exploratory testing**, usability and UX evaluation, ad-hoc scenarios.
* Low initial setup/cost for small projects or one-time checks.
* Flexible when requirements change rapidly (no time to maintain scripts).
* Good for validating visual elements and human judgment (e.g., “is the message understandable?”).

**Manual testing — limitations**

* Time-consuming for repetitive regression cycles.
* Prone to human error and inconsistent execution.
* Hard to scale for frequent releases/CI/CD.
* Less efficient for large data sets and performance checks.

**Automation — benefits**

* Executes repetitive regression fast and consistently.
* Enables frequent, reliable checks in CI/CD pipelines.
* Scales to large test suites and data-driven testing.
* Useful for cross-browser and performance scenarios when combined with tools.

**Automation — limitations**

* Upfront cost: framework + script development + infrastructure.
* Maintenance overhead when UI/requirements change frequently.
* Not suitable for exploratory tests, visual tweaks, or one-off checks.
* Requires skilled resources (scripting/architecture knowledge).

**Hands-on hybrid approach — insurance portal**

* *Automation:* Implement automated regression (Selenium + TestNG) for 300 stable test cases (login, policy search, premium calc, payment workflow). Run nightly and on PRs.
* *Manual:* Use manual testers for new features, UX, exploratory testing, and for validating third-party integrations in early sprints.
  This mixed approach gives speed + human insight, reduces release risk and maintenance cost.

---


---

## **16. How do you ensure completeness of test coverage when requirements are ambiguous?**

**Answer:**

* Clarify ambiguities with **Business Analysts, SMEs, and Product Owners** early.
* Use **Requirement Traceability Matrix (RTM)** to map available requirements to test cases.
* Apply **exploratory testing** to uncover missing scenarios.
* Derive test conditions from **process flows, use cases, UI wireframes, prototypes, or domain knowledge** when requirements are incomplete.
* Conduct **peer reviews** to validate coverage.

**Hands-on Example:**
While testing an **insurance premium calculator**, the requirement only mentioned *“age factor applied”* but not specific values.

* I collaborated with SMEs to confirm ranges (18–25, 26–40, 41–60, 60+).
* Created **equivalence partition tests** for each range and added **boundary value cases** (e.g., 25, 26, 40, 41).
* Used RTM to ensure every premium rule had at least one mapped test case.

---

## **17. What are the best practices for writing reusable test cases?**

**Answer:**

* Use **modular and atomic design** — each test case should validate one functionality.
* Use **parameters/variables** for test data instead of hardcoding.
* Write **generic preconditions and postconditions**.
* Avoid duplication by **grouping common steps** (e.g., login) into reusable functions/macros.
* Maintain test cases in a **centralized repository** (ALM/JIRA/Xray).

**Hands-on Example:**
For a **banking portal**:

* Instead of writing login steps in 50 different test cases, I created a **Login Reusable Test Case (TC-001)**.
* Other test cases reference TC-001 as a **precondition**.
* When login flow changed (OTP introduced), I updated only TC-001, and all dependent cases remained valid.

---

## **18. How do you handle test data management in large, enterprise-scale projects?**

**Answer:**

* Create a **central test data repository** with categorized datasets.
* Use **masked production data** for realistic scenarios while ensuring compliance.
* Maintain **data refresh cycles** aligned with test cycles.
* Automate **data creation scripts** for repeatability.
* Ensure **unique datasets** for parallel executions to avoid conflicts.

**Hands-on Example:**
In **superannuation fund withdrawal testing**, we needed accounts with different contributions, ages, and employers.

* Extracted **masked production data** to cover variety.
* Created **SQL scripts** to generate missing combinations (e.g., accounts with 3 employers).
* Built **data refresh automation** in Jenkins to reset DB nightly for SIT.

---

## **19. Explain risk-based testing. How do you prioritize test cases based on risk?**

**Answer:**
Risk-based testing means focusing testing effort on the areas of highest **business impact** and **probability of failure**.

**Steps:**

1. Identify risks → business criticality, regulatory impact, technical complexity.
2. Score risks (High, Medium, Low).
3. Map test cases to risks.
4. Prioritize test execution — run **High-risk cases first**.

**Hands-on Example:**
In a **payment gateway integration project**,

* Risk: Failed transactions → **High impact, Medium likelihood**.
* Testcases for *transaction reversals, refunds, retries* marked High priority.
* Cosmetic UI alignment issues → Low priority, tested later.
  This ensured **critical financial risks** were validated first.

---

## **20. How do you calculate test execution progress and report it to stakeholders?**

**Answer:**

* **Progress metrics:**

  * % of planned test cases executed = (Executed / Planned) × 100.
  * % pass/fail/block ratio.
  * Defect density (defects per module/feature).
* Reports via **dashboards, daily status reports, or burndown charts**.

**Hands-on Example:**
For a **wealth management portal UAT**:

* 500 test cases planned.
* By Day 5: 300 executed (240 Passed, 40 Failed, 20 Blocked).
* Execution progress = (300/500) × 100 = 60%.
* Daily report showed risk → “20 blocked due to missing tax API.” Escalated for fix.

---

## **21. What are static testing techniques? How do they differ from dynamic testing?**

**Answer:**

* **Static testing:** Testing without execution (reviews, walkthroughs, inspections, static analysis). Purpose: detect defects early in documents/code.
* **Dynamic testing:** Involves executing the software to validate functionality.

**Hands-on Example:**

* *Static:* Reviewed an **FSD document** and found missing rule about “minimum policy term 5 years.”
* *Dynamic:* Later executed policy creation and confirmed error messages for <5 years.

**Benefit:** Static testing catches issues earlier and cheaper.

---

## **22. How would you design test cases for boundary value and equivalence partitioning?**

**Answer:**

* **Equivalence Partitioning (EP):** Divide input into valid/invalid classes, test one value from each.
* **Boundary Value Analysis (BVA):** Test values at boundaries (min, max, just below, just above).

**Hands-on Example:**
Requirement: “Valid age for policy = 18–60.”

* EP: {<18 (invalid)}, {18–60 (valid)}, {>60 (invalid)}.
* BVA: Test {17, 18, 60, 61}.
  This minimizes cases but maximizes defect detection in critical ranges.

---

## **23. What are non-functional testing attributes you focus on during test planning?**

**Answer:**

* **Performance:** Response time, throughput, scalability.
* **Security:** Authentication, authorization, data encryption, vulnerability.
* **Usability:** Ease of use, accessibility, UI consistency.
* **Reliability:** Uptime, error recovery.
* **Compatibility:** Browser, device, OS, integration support.
* **Compliance:** Adherence to regulations (e.g., PCI DSS, AML, GDPR).

**Hands-on Example:**
In a **BFSI app**, we tested:

* Performance → API response ≤ 2s.
* Security → 2FA login, SQL injection checks.
* Compliance → Ensure masking of customer SSN in UI/logs.

---

## **24. Explain shift-left testing and how it impacts project delivery.**

**Answer:**
**Shift-left** means moving testing activities earlier in SDLC (requirements/design phases).
Benefits:

* Catch defects earlier (cheaper to fix).
* Improved collaboration between Dev + QA (Agile/DevOps).
* Faster feedback, reduces rework.

**Hands-on Example:**
In **Agile sprints**, testers participated in **backlog grooming** and wrote acceptance tests before development.

* Found missing acceptance criteria → added negative scenarios early.
* Result: Defect leakage reduced by 30%, sprint velocity improved.

---

## **25. How do you identify gaps in requirements while reviewing BRD or FSD?**

**Answer:**

* Check for **missing workflows** (alternate/exception flows).
* Compare against **business rules, domain knowledge, regulatory standards**.
* Create **use-case diagrams** to visualize gaps.
* Ask clarifying questions during walkthroughs.

**Hands-on Example:**
BRD for **fund withdrawal** didn’t mention handling “partial withdrawal.”

* Flagged gap → business confirmed it should be supported.
* Added requirements + test cases early, avoiding rework later.

---

## **26. What is exploratory testing and when do you prefer it over scripted testing?**

**Answer:**
Exploratory testing = simultaneous learning, designing, and executing tests. No predefined test cases — tester explores the app guided by intuition and domain knowledge.

**When useful:**

* Early stages when requirements unclear.
* When time is short (smoke/quick checks).
* To supplement scripted regression (finding edge cases).

**Hands-on Example:**
In an **insurance portal**, exploratory testing revealed that entering a *comma in beneficiary name field* caused a crash — not covered in scripted cases.

---

## **27. How do you perform impact analysis when a defect fix is applied in a regression cycle?**

**Answer:**
Steps:

1. Identify module/functionality changed.
2. Check linked test cases in RTM.
3. Review dependencies (upstream/downstream systems, APIs, DB).
4. Select regression cases covering impacted areas.
5. Re-execute those + high-risk scenarios.

**Hands-on Example:**
Fix in **premium calculation logic** → impacted:

* Policy creation, renewal, billing, statement generation.
* Selected 40 regression test cases covering these flows from RTM.
* Avoided full regression (600+ cases) but ensured impacted modules validated.

---

## **28. What are key metrics you track in test management and why?**

**Answer:**

1. **Test case execution:** % executed, passed, failed, blocked.
2. **Defect density:** defects per module or KLOC → quality indicator.
3. **Defect leakage:** # of defects found in UAT/Prod vs SIT → measures test effectiveness.
4. **Requirement coverage:** % of requirements tested.
5. **Test effort variance:** actual vs planned effort.
6. **Defect severity distribution:** % of high/critical defects.

**Hands-on Example:**
In a release:

* Execution: 90% executed, 85% pass.
* Defect leakage: Only 3 defects leaked to UAT vs avg 10 → big improvement.
  This showed stakeholders the **quality maturity trend**.

---

## **29. How do you ensure defect prevention instead of only defect detection?**

**Answer:**

* Participate in **requirements/design reviews** (early defect identification).
* Apply **static testing** (peer reviews, code reviews).
* Implement **coding standards + unit testing**.
* Encourage **pair programming** or dev-QA collaboration.
* Use **test automation in CI/CD** for faster feedback.
* Conduct **retrospectives** → learn from past defect causes.

**Hands-on Example:**
After frequent **data mapping defects** in a migration project, we introduced **peer reviews of mapping documents** before implementation. Defect rate dropped by 40% in next sprint.

---

## **30. What steps do you take to ensure traceability between business requirements and test execution?**

**Answer:**

* Use **RTM in ALM/JIRA** to link requirements → test cases → test execution → defects.
* Review traceability during test planning to avoid gaps.
* Automate traceability updates (tools sync requirement IDs with testcases).
* Share traceability reports with stakeholders for sign-off.

**Hands-on Example:**
In a **regulatory compliance project** (AML rules):

* Each requirement tagged with ID (AML-01, AML-02).
* Test cases linked in JIRA Xray.
* At execution: Report showed 95% AML requirements covered and 80% passed.
* Gaps flagged → wrote missing cases before release.

---

Excellent 👍 Now let’s continue with **Skill 1 – Core Testing Skills** and expand the **Scenario-based & Hands-on Questions (Q31–Q50)** with detailed answers and **practical BFSI/Insurance examples**.

---

# **Skill 1: Core Testing Skills – Scenario/Project Hands-on (Q31–Q50)**

---

## **31. You are assigned to test a core banking application. How would you approach test planning for customer onboarding?**

**Answer:**

* Understand requirements → KYC, account opening, email/SMS notifications, integration with credit bureau.
* Prepare **test scenarios** (happy path, alternate flows, exceptions).
* Define **test data strategy** (valid IDs, invalid IDs, duplicate applicants).
* Identify **dependencies** (CRM, AML screening system).
* Document entry/exit criteria, resources, environment needs.

**Hands-on Example:**

* Scenario: Customer submits ID proof.
* Test cases: Valid ID → account created; Expired ID → error “Invalid ID.”
* Integration: Validate data flows into CRM & AML system.
* Reporting: Daily execution updates + defect triage with BA/Dev.

---

## **32. Your project deadline is tight, and you cannot test all features. How do you decide what to test and what to skip?**

**Answer:**

* Apply **risk-based testing** — focus on high-priority business-critical modules.
* Discuss with stakeholders which features are **“must-have” vs “nice-to-have.”**
* Execute **smoke + regression suite** for core flows.
* Document **deferred areas** and obtain stakeholder approval.

**Hands-on Example:**
In a **superannuation portal**, deadline 2 weeks:

* Focus: contribution processing, fund withdrawal, reporting → business critical.
* Deferred: cosmetic UI alignment issues, non-core reports.
* Result: Critical workflows validated before go-live, with deferred items planned post-release.

---

## **33. You are leading testing for a payment gateway integration. How do you ensure accuracy of transaction data?**

**Answer:**

* Validate **transaction logs** in DB and reconcile with payment gateway logs.
* Test **different payment methods** (credit card, debit, net banking, wallet).
* Verify **retry logic** for failed payments.
* Ensure **security testing** (masking card details, PCI compliance).

**Hands-on Example:**
Executed transactions:

* \$100 payment via credit card → check DB, gateway, and invoice all show \$100.
* Negative: Timeout → verify retry attempt + no duplicate debit.
* Reconciliation report matched transactions 1:1.

---

## **34. During SIT, you find a defect that impacts multiple modules. How would you log, track, and escalate it?**

**Answer:**

* Log defect with **detailed steps, screenshots, impacted modules, severity = Critical**.
* Link all impacted test cases in ALM/JIRA.
* Escalate in **defect triage meeting** with Dev + PM.
* Track until closure and plan regression in impacted modules.

**Hands-on Example:**
Found defect: *“Date of birth format issue breaks onboarding, KYC, and policy creation.”*

* Logged DEF-121 in JIRA.
* Marked severity Critical, linked 15 test cases failing.
* Escalated in triage → hotfix prioritized.

---

## **35. A stakeholder challenges your test coverage report, saying it's incomplete. How do you defend and validate it?**

**Answer:**

* Share **RTM report** showing mapping of requirements → test cases → execution results.
* Highlight **coverage % (functional, requirement, risk coverage)**.
* Explain **out-of-scope items** if documented.
* Invite stakeholder to review gaps together.

**Hands-on Example:**
In UAT, stakeholder claimed *“retirement calculator not covered.”*

* Showed RTM: Req RQ-210 mapped to TC-310, TC-311 (executed & passed).
* Demoed execution logs.
* Issue turned out to be new *Change Request* not in BRD → clarified and added test case.

---

## **36. You are testing a superannuation fund withdrawal process. Walk through your end-to-end test case design.**

**Answer:**
**Steps:**

1. Precondition: Member with contributions.
2. Login → request withdrawal → choose partial/full.
3. Validate eligibility (age, rules).
4. Verify tax applied.
5. Check payment triggered to bank account.
6. Verify member receives email/SMS notification.

**Hands-on Example:**

* TC-401: Member age 65, full withdrawal → \$10,000 payout, 10% tax deducted, email received.
* Negative: Age 25, full withdrawal → error “Not eligible for withdrawal before 60.”

---

## **37. You are asked to provide test estimates for a new insurance workflow automation project. How would you approach it?**

**Answer:**

* Break down requirements into **testable modules**.
* Use **historical data** (avg time to design/execute per test).
* Apply **work breakdown structure (WBS)**.
* Add buffer for environment/setup/defect retests.

**Hands-on Example:**
Workflow = 150 test cases.

* Design: 0.5 hr × 150 = 75 hr.
* Execution: 0.75 hr × 150 = 112 hr.
* Retest: 20% fail rate × 0.25 hr = 7.5 hr.
* Total \~195 hr.
  Added 10% buffer → \~215 hr.

---

## **38. During execution, you discover multiple showstopper defects. What steps do you take to minimize delivery impact?**

**Answer:**

* Log all defects with **clear severity and business impact**.
* Escalate via **defect triage + risk report**.
* Suggest **workarounds** for UAT continuity if possible.
* Re-prioritize regression to validate fixes faster.

**Hands-on Example:**
In a **claims workflow**, payout module failed → blocked UAT.

* Logged defect, escalated to PM.
* Workaround: Used **mock payment API** for UAT progression.
* Once fix delivered, ran **focused regression** on payout + impacted modules.

---

## **39. You are testing a legacy system migration to a new platform. How would you validate data integrity and accuracy?**

**Answer:**

* Use **ETL test scripts** to compare old vs new DB records.
* Validate **record counts, key field mappings, transformations**.
* Perform **sample E2E transactions** in new system.
* Automate **data reconciliation scripts** where possible.

**Hands-on Example:**
Migrated **1M policies** from Mainframe to Oracle.

* Wrote SQL: Count check (1M = 1M).
* Field-level validation: Policy #, DOB, Premium matched.
* Sample 100 random policies → validate statements in new system.

---

## **40. You are working with business SMEs during UAT. They raise more issues verbally instead of defect tools. How do you manage and document these?**

**Answer:**

* Encourage SMEs to log in tool; if not possible, QA logs on their behalf.
* Document in **daily UAT issue log** → circulate with stakeholders.
* Track status in **defect triage**.

**Hands-on Example:**
During **wealth UAT**, SME said “interest rate calculation wrong.”

* I logged in JIRA with full steps.
* Added SME’s email in comments.
* Ensured traceability + accountability.

---

## **41. A developer rejects your defect saying it's "not reproducible." How do you handle this situation?**

**Answer:**

* Re-run test with **detailed logs/screenshots/DB dumps**.
* Pair with developer to reproduce in same environment.
* If environment/data-specific, highlight conditions.
* If truly invalid, close with evidence.

**Hands-on Example:**
Defect: *“Claim screen crashes on beneficiary name with ‘&’ symbol.”*
Dev said not reproducible.

* Retested → captured HAR logs + DB entries.
* Shared steps → dev found bug occurred only in UAT, not Dev env (config mismatch).

---

## **42. How do you map business requirements to test cases in ALM tools (like JIRA or HP ALM)?**

**Answer:**

* Import requirements into ALM/JIRA.
* Link each requirement → one or more test cases.
* Use RTM dashboard to track coverage.
* During execution, link defects back to requirement → full traceability.

**Hands-on Example:**
In **JIRA Xray**:

* RQ-210 (Retirement Calculator) → TC-310, TC-311.
* TC-310 executed → Failed → DEF-401 logged.
* Report showed RQ-210 coverage incomplete until fix.

---

## **43. You are asked to mentor junior testers on writing effective test cases. How would you demonstrate this?**

**Answer:**

* Start with **requirement analysis session**.
* Show how to create **scenarios first, then test cases**.
* Demonstrate **good practices**: clear steps, expected result, traceability.
* Conduct **peer reviews** of their test cases.

**Hands-on Example:**
I gave juniors a requirement: “Fund withdrawal before 60 requires penalty.”

* One wrote vague case: “Check withdrawal.”
* I refined it into:

  * TC: Withdraw \$500 at age 55 → Expect: Penalty applied, balance updated.
* Explained why specificity = better coverage.

---

## **44. A regression suite has grown too large. How do you optimize it without losing coverage?**

**Answer:**

* Identify **duplicate/redundant test cases**.
* Use **risk-based prioritization** → keep high-value tests.
* Automate repetitive test cases.
* Maintain a **smoke suite (daily)** + **full suite (weekly/major release)**.

**Hands-on Example:**
Regression suite = 2000 cases for **insurance portal**.

* Reduced to 800 critical cases by removing duplicates.
* Built 150 automated smoke cases (Selenium + Jenkins).
* Saved 3 days per regression run.

---

## **45. During execution, environment instability causes repeated test failures. How do you manage and communicate this to stakeholders?**

**Answer:**

* Distinguish **environment issues vs real defects**.
* Log **environment issues** separately in JIRA/Confluence.
* Escalate to **environment support team**.
* Report progress as **% blocked due to environment issues**.

**Hands-on Example:**
SIT had 40% blocked due to DB crashes.

* Reported daily → “200 cases planned, 80 blocked due to DB outage.”
* PM escalated infra issue → fixed.
* After fix, reran blocked tests and achieved coverage.

---

## **46. You are performing E2E testing for an insurance claim process involving multiple systems (CRM, Payments, Core Insurance). How do you design and coordinate?**

**Answer:**

* Create **cross-system E2E scenarios** (claim submission → adjudication → payment → CRM update).
* Ensure test data is synced across systems.
* Coordinate execution with system owners.
* Log defects specifying **which system caused issue**.

**Hands-on Example:**
E2E flow:

1. Submit claim in portal.
2. Claim adjudicated in core insurance.
3. Payment triggered → Payment gateway.
4. CRM updates claim status.
   Verified data consistency across all 3 DBs.

---

## **47. You are asked to deliver a daily test status report for an enterprise release. What key sections will you include?**

**Answer:**

* Planned vs executed test cases.
* Pass/Fail/Blocked counts.
* Defects summary (by severity).
* Environment issues.
* Risks/next steps.

**Hands-on Example:**
*Daily Report – Day 4:*

* Planned: 120, Executed: 100 (80 Pass, 15 Fail, 5 Blocked).
* Defects: 10 Open (3 Critical, 4 Major, 3 Minor).
* Blockers: Payment API down.
* Next steps: Regression cycle 2 tomorrow.

---

## **48. A project uses Agile methodology. How do you ensure your test cases align with frequent requirement changes?**

**Answer:**

* Write **lean, modular test cases** that can adapt.
* Use **living documentation** (Confluence, Gherkin in Cucumber).
* Update test cases per sprint as backlog changes.
* Automate regression suite for stability.

**Hands-on Example:**
In sprint 3, “policy renewal” requirement changed → added late fee.

* Updated Gherkin:

  ```
  Scenario: Renew policy with overdue payment  
  Given policy expired  
  When renewal payment is made  
  Then system applies 2% late fee  
  ```
* Ensured regression suite updated before sprint review.

---

## **49. You are assigned to conduct root cause analysis of recurring defects. Walk through your approach.**

**Answer:**

* Categorize defects (requirement, design, coding, environment, test data).
* Identify patterns (e.g., most defects in premium calculation).
* Discuss with dev/BA team for preventive actions.
* Document findings in **RCA report**.

**Hands-on Example:**
Recurring defects: Incorrect tax applied.

* RCA: Ambiguity in tax rule requirements.
* Action: Introduced **requirements review checklist** with tax SME.
* Result: Defects reduced by 50% next release.

---

## **50. You are asked to lead testing for a financial compliance change (e.g., regulatory tax update). How do you structure your test plan?**

**Answer:**

* Scope → only impacted modules (tax calculation, reporting, invoices).
* Entry criteria → new tax rules signed off.
* Test data → different scenarios (old vs new tax year).
* Test cases → cover boundary conditions (transition date, exemptions).
* Exit criteria → 100% requirement coverage, no open critical defects.

**Hands-on Example:**
Change: New tax = 15% (was 10%).

* Test: Policy purchased 31-Mar → old rate (10%).
* Policy purchased 1-Apr → new rate (15%).
* Validated invoices, DB entries, reports.
* Ensured compliance report matched new rules.

---

Perfect 👍 Let’s start **Skill 2: Testing Types & Methodologies** and expand **Q1–Q15 (Basic Questions)** with descriptive answers and **hands-on BFSI/Insurance examples**.

---

# **Skill 2: Testing Types & Methodologies – Q1 to Q15**

---

## **1. What is the difference between System Testing and System Integration Testing (SIT)?**

**Answer:**

* **System Testing:** End-to-end validation of a *single application/system* against functional and non-functional requirements. Focus is internal to that system.
* **System Integration Testing (SIT):** Validation of *data flows and interactions* between multiple integrated systems/modules. Ensures systems work together as expected.

**Hands-on Example:**

* *System Testing:* Test policy creation module in an insurance portal → create policy, verify premium, issue policy number.
* *SIT:* Validate policy creation data flows to **CRM**, **billing system**, and **reporting system** correctly.

---

## **2. Define User Acceptance Testing (UAT) and explain its purpose.**

**Answer:**

* **UAT** is testing performed by business users/SMEs to validate whether the system meets business needs and is fit for purpose.
* Purpose: Confirm business processes, compliance, and readiness for production release.

**Hands-on Example:**
For **superannuation fund withdrawal**, UAT cases included:

* Withdraw \$5,000 at age 65 → correct tax applied.
* Member receives **SMS/email notification**.
  Business SME confirmed outcome → signed off for production.

---

## **3. What is Regression Testing? Why is it important?**

**Answer:**

* Regression testing = re-executing test cases to confirm that new code changes haven’t broken existing functionality.
* Important because BFSI systems have complex integrations → small changes may cause unintended impacts.

**Hands-on Example:**
When fixing **policy renewal bug**, ran regression on:

* New business, renewal, cancellations, payment workflows.
  Found defect in *auto-renewal* module → caught early before UAT.

---

## **4. Explain End-to-End (E2E) Testing with an example.**

**Answer:**

* E2E testing validates the entire business process across multiple systems/modules.
* Covers **real-life user journeys** from start to finish.

**Hands-on Example:**
E2E flow for **insurance claim settlement:**

1. Submit claim in portal.
2. Adjudication in core insurance.
3. Payment triggered to bank account.
4. CRM updates claim status.
5. Customer receives notification.
   Each step validated for data consistency and correctness.

---

## **5. What is the difference between functional and non-functional testing?**

**Answer:**

* **Functional testing:** Verifies system functions against requirements (what system does).
* **Non-functional testing:** Validates quality attributes (how system performs under conditions).

**Hands-on Example:**

* Functional: Test premium calculation formula.
* Non-functional: Test that calculation completes within **2 seconds** under load of 100 concurrent users.

---

## **6. What is unit testing, and who usually performs it?**

**Answer:**

* Unit testing = testing smallest units of code (methods, classes, functions) in isolation.
* Usually performed by developers during coding phase.

**Hands-on Example:**

* Developer wrote unit tests for **calculatePremium()** method.
* Covered cases: age <25, age >60, different coverage values.
* Used JUnit → validated outputs before integration.

---

## **7. Define smoke testing and sanity testing. When do you use them?**

**Answer:**

* **Smoke Testing:** High-level check of critical functionality to ensure build is stable. (“Build verification test”).
* **Sanity Testing:** Focused, narrow check after small changes/bug fixes to verify they work.

**Hands-on Example:**

* Smoke: After deployment, tested login, policy search, claim submission.
* Sanity: After bug fix in premium calculation, tested only premium calculation with sample inputs.

---

## **8. What is confirmation testing (re-testing)? How is it different from regression?**

**Answer:**

* **Confirmation testing (Re-testing):** Re-run failed test cases after a fix to confirm defect is resolved.
* **Regression testing:** Re-run broader set of tests to ensure fix didn’t impact other areas.

**Hands-on Example:**

* Defect: DOB in future allowed in onboarding.
* Confirmation: Re-ran same test case → now error message displayed.
* Regression: Also tested other DOB-related rules (age eligibility for policy).

---

## **9. What is exploratory testing, and how is it different from scripted testing?**

**Answer:**

* **Exploratory testing:** Unscripted, simultaneous learning, designing, executing. Tester explores system with domain knowledge.
* **Scripted testing:** Based on predefined test cases with set steps and expected results.

**Hands-on Example:**
In **insurance claim portal**, exploratory testing uncovered a crash when entering symbols in name field → not in scripted tests.

---

## **10. Explain Alpha Testing vs Beta Testing.**

**Answer:**

* **Alpha Testing:** Done by internal QA/business teams in a controlled environment before external release.
* **Beta Testing:** Done by selected external users in real-world environment before full release.

**Hands-on Example:**

* Alpha: In-house testers validate **new policy creation module** in QA.
* Beta: Select agents/customers try portal in UAT/pre-prod before go-live.

---

## **11. What are white-box testing techniques?**

**Answer:**

* Testing with knowledge of internal code. Common techniques:

  * **Statement coverage** → execute all lines.
  * **Branch coverage** → execute all if/else paths.
  * **Path coverage** → execute all logical paths.

**Hands-on Example:**
In premium calculation method:

```java
if(age < 25) premium = base*1.2;
else if(age < 60) premium = base*1.0;
else premium = base*1.5;
```

* White-box tests → ensure all 3 branches executed.

---

## **12. What is black-box testing, and what techniques are commonly used?**

**Answer:**

* Testing without knowledge of internal code, focusing on inputs/outputs.
* Techniques:

  * Equivalence Partitioning
  * Boundary Value Analysis
  * Decision Table Testing
  * State Transition Testing

**Hands-on Example:**
Requirement: Age 18–60 valid.

* EP: {<18}, {18–60}, {>60}.
* BVA: Test {17, 18, 60, 61}.

---

## **13. What is acceptance criteria, and how does it relate to UAT?**

**Answer:**

* **Acceptance criteria:** Predefined conditions that must be met for a requirement/user story to be accepted by business.
* Basis for UAT — test cases are designed around acceptance criteria.

**Hands-on Example:**
User story: *“As a member, I should be able to withdraw funds after 60 years.”*

* Acceptance criteria: Member age ≥ 60, withdrawal allowed, tax applied, confirmation email sent.
* UAT: Test cases directly validated these criteria.

---

## **14. Explain the concept of Agile testing. How is it different from waterfall testing?**

**Answer:**

* **Agile testing:** Testing is continuous, collaborative, and integrated into sprints. Testers participate from requirement discussions to release.
* **Waterfall testing:** Sequential; testing starts only after development is complete.

**Hands-on Example:**

* Agile: In sprint 1, tester reviewed user stories, wrote acceptance criteria, automated regression early.
* Waterfall: Tester waited until full insurance portal built → higher defect leakage.

---

## **15. What is meant by shift-left testing? Why is it used?**

**Answer:**

* Shift-left = moving testing earlier in SDLC (requirements/design).
* Used to detect defects earlier (cheaper to fix), improve collaboration, and reduce rework.

**Hands-on Example:**
During **backlog grooming**, QA asked: *“What happens if member withdraws funds before 60?”* → business clarified exception flow.

* Test cases created before development → defect prevented.

---

Perfect 👍 Let’s now expand **Skill 2: Testing Types & Methodologies – Advanced (Q16–Q30)** with **descriptive answers + hands-on BFSI/Insurance examples**.

---

# **Skill 2: Testing Types & Methodologies – Advanced (Q16–Q30)**

---

## **16. How do you determine the scope of SIT vs UAT in large financial projects?**

**Answer:**

* **SIT Scope:** Technical correctness — interfaces, data flow, system rules.
* **UAT Scope:** Business correctness — end-to-end workflows, compliance, usability.
* Define scope in **Test Strategy/Test Plan** → reviewed & signed by stakeholders.

**Hands-on Example:**

* *SIT:* Validate premium calculation formula works correctly, policy data flows from **CRM → Core Insurance → Billing**.
* *UAT:* Business SME checks if policy lifecycle matches regulatory compliance, invoices match customer expectations.

---

## **17. What challenges do you face in regression testing, and how do you overcome them?**

**Answer:**
**Challenges:**

* Large suite size → time-consuming.
* Frequent changes → test case maintenance overhead.
* Environment/data instability.

**Solutions:**

* Prioritize using **risk-based testing**.
* Automate stable, repetitive cases.
* Maintain **smoke + sanity packs** for quick checks.

**Hands-on Example:**
In a **superannuation fund portal**, regression = 2000+ cases.

* Reduced to 600 critical cases.
* Automated 300 with Selenium + Jenkins nightly runs.
* Remaining tested manually → reduced cycle from 10 days → 4 days.

---

## **18. How do you plan E2E testing for a multi-application landscape (e.g., CRM + Core Banking + Payments)?**

**Answer:**

* Identify all systems & integration points.
* Define **cross-system test scenarios**.
* Ensure **test data consistency** across systems.
* Coordinate execution with multiple teams.

**Hands-on Example:**
E2E flow for **loan approval**:

1. Customer applies in CRM.
2. Loan eligibility validated in Core Banking.
3. Payment triggered via Payment Gateway.
4. Statement generated in Reporting System.
   Test case executed across all → verified consistency in DB & reports.

---

## **19. What techniques do you use for test case prioritization in regression?**

**Answer:**

* **Business criticality:** Core financial transactions (payments, withdrawals).
* **Recent changes:** Modules impacted by new dev work.
* **Defect-prone areas:** Modules with past high defect density.
* **Compliance/regulatory impact.**

**Hands-on Example:**
In **insurance system regression**, prioritized:

1. Premium calculation (high business impact).
2. Claims workflow (recently modified).
3. Fund rollover (compliance-critical).
   UI alignment deferred → low priority.

---

## **20. How do you implement continuous testing in a DevOps/CI-CD pipeline?**

**Answer:**

* Integrate **automated test suites** (API + UI) into CI/CD pipeline.
* Trigger regression tests on **every code commit/build**.
* Generate **automated reports** (Allure, Extent Reports).
* Block deployment if critical tests fail.

**Hands-on Example:**
CI/CD pipeline for **insurance portal** in Jenkins:

1. Build triggered on Git commit.
2. Unit tests run.
3. API tests (Postman/Newman) executed.
4. Selenium regression suite runs in parallel.
5. Only if all tests passed → deploy to UAT.

---

## **21. How do you ensure requirement coverage across SIT and UAT?**

**Answer:**

* Maintain **RTM (Requirement Traceability Matrix)**.
* SIT: Map technical/system requirements → test cases.
* UAT: Map business/user requirements → UAT cases.
* Generate coverage reports.

**Hands-on Example:**
Requirement: *“Withdrawal after age 60.”*

* SIT: Test system validation for DOB >= 60.
* UAT: SME tests real-world scenario → 65-year-old withdrawing funds → tax deduction + email received.

---

## **22. Explain how Agile ceremonies (sprint planning, retrospectives) impact testing activities.**

**Answer:**

* **Sprint Planning:** QA reviews stories, defines acceptance criteria, prepares test scenarios.
* **Daily Stand-ups:** Discuss blockers, coordinate test execution.
* **Sprint Review:** Demo tested features to stakeholders.
* **Retrospectives:** Identify process improvements (e.g., increase test automation).

**Hands-on Example:**
In Sprint 5 (claims processing):

* Planning → QA asked about “partial withdrawal rules.”
* Review → QA demoed automation of claims E2E.
* Retrospective → team decided to integrate early API testing → reduced SIT defects.

---

## **23. How do you design test cases for business process testing (BPT) in financial systems?**

**Answer:**

* Break process into **modular business components**.
* Design test cases by combining reusable modules.
* Ensure **end-to-end coverage** of workflows.

**Hands-on Example:**
Business process: **Policy issuance**.
Modules: Customer onboarding, KYC check, Premium calculation, Policy generation.

* Created modular test scripts.
* BPT test = combining modules in ALM → executed E2E flow.

---

## **24. What are the challenges of UAT testing with business SMEs, and how do you manage them?**

**Answer:**
**Challenges:**

* Limited availability of SMEs.
* Preference for “ad-hoc” testing instead of structured execution.
* Gaps in defect documentation.

**Solutions:**

* Provide SMEs with **UAT playbook** (test scenarios, data, login steps).
* QA assists in defect logging.
* Daily sync meetings → track execution.

**Hands-on Example:**
In UAT for **fund rollover system**, SMEs raised defects verbally.

* QA logged them in JIRA with steps.
* Shared **daily UAT tracker** → improved visibility and accountability.

---

## **25. How do you plan regression automation in an Agile project with frequent releases?**

**Answer:**

* Identify **stable, reusable test cases**.
* Build automation framework (Selenium + Cucumber).
* Integrate into CI/CD pipeline.
* Incrementally add new automated cases each sprint.

**Hands-on Example:**
In **insurance portal Agile project**,

* Sprint 1: Automated login & policy search.
* Sprint 2: Added policy creation scenarios.
* Sprint 3: Added claims workflows.
  Result: By Sprint 5, 60% regression automated → faster sprint regression.

---

## **26. How do you balance manual and automated regression testing?**

**Answer:**

* Automate **stable, repetitive regression** cases.
* Keep manual for: new features, exploratory, usability.
* Maintain hybrid suite (e.g., 70% automated + 30% manual).

**Hands-on Example:**
For **superannuation portal**:

* Automated 400 stable cases (policy creation, contributions, withdrawals).
* Kept 150 manual cases for UI/UX, ad-hoc flows.
  Balanced execution time vs coverage.

---

## **27. What is the role of risk-based testing in deciding testing methodology?**

**Answer:**

* Prioritize testing effort on areas with **high risk** (business impact + likelihood of failure).
* Choose methodology accordingly:

  * High risk → thorough regression + automation.
  * Low risk → exploratory or smoke checks.

**Hands-on Example:**
For a **tax regulation change**:

* Risk = High (compliance-critical).
* Methodology = Detailed scripted tests + dual validation by QA + SME.
  For UI enhancements = Low risk → exploratory testing.

---

## **28. How do you track test coverage metrics across SIT, UAT, and regression cycles?**

**Answer:**

* Use **ALM/JIRA dashboards** for requirement → test case → execution linkage.
* Metrics: Requirement coverage, Test execution %, Pass/Fail %, Defect distribution.

**Hands-on Example:**
In **wealth management system SIT**:

* Req coverage = 95% mapped.
* Execution = 80% complete, 75% passed.
* UAT = 70% complete, 90% passed.
  Reported coverage in daily dashboards for stakeholders.

---

## **29. What is the difference between big bang integration testing and incremental integration testing?**

**Answer:**

* **Big Bang Integration:** Integrate all modules at once, test together → faster but riskier.
* **Incremental Integration:** Test modules step by step (Top-down, Bottom-up, Sandwich). Safer, easier defect isolation.

**Hands-on Example:**

* Big Bang: Integrated CRM + Core Insurance + Billing at once → 50 defects, difficult to isolate.
* Incremental: Tested CRM → Insurance, then Insurance → Billing → easier debugging and stable progression.

---

## **30. How do you integrate performance and security testing into your overall methodology?**

**Answer:**

* Include **non-functional test planning** in strategy.
* Use **performance tools** (JMeter, LoadRunner) for load/stress testing.
* Use **security tools** (OWASP ZAP, Burp Suite) for vulnerability checks.
* Schedule performance & security tests in **pre-production environment**.

**Hands-on Example:**
For **payment gateway project**:

* Performance: Simulated 1000 concurrent users with JMeter → response < 2s.
* Security: Ran OWASP checks → fixed SQL injection risk in login API.
* Results included in **final test summary report** before go-live.

---

Great 👍 Let’s wrap up **Skill 2: Testing Types & Methodologies** by expanding the **Scenario-based Q31–Q50** with **descriptive answers + real BFSI/Insurance hands-on examples**.

---

# **Skill 2: Testing Types & Methodologies – Scenario-based (Q31–Q50)**

---

## **31. You are leading SIT for an insurance claim settlement application. How do you ensure integration points are validated?**

**Answer:**

* Identify all integration points (CRM, Core Insurance, Payment Gateway, Notifications).
* Design SIT test cases focusing on **data consistency across systems**.
* Use DB queries/logs to verify data transfer.
* Coordinate with integration/system owners.

**Hands-on Example:**
Claim submitted in Portal → Claim ID passed to Core → Adjudication result sent to Payments → Settlement reflected in CRM.

* Verified Claim ID = same across all DBs.
* Compared payment logs vs settlement report.

---

## **32. Business users are not available for UAT on time. How do you mitigate risks and proceed?**

**Answer:**

* Identify **critical UAT flows** and run **pre-UAT tests** by QA team.
* Prepare **UAT scripts & data** in advance to save SME time.
* Escalate availability issue to project manager.
* Negotiate extended UAT window if needed.

**Hands-on Example:**
In a **wealth management portal UAT**, SMEs delayed by 1 week.

* QA executed smoke pack of 50 UAT cases.
* Logged 10 defects proactively.
* SMEs executed remaining 200 cases faster since major blockers already resolved.

---

## **33. You are testing a superannuation withdrawal process involving multiple systems. How do you design E2E test coverage?**

**Answer:**

* Define flow: Portal → Core Super System → Payments → Reporting.
* Cover **positive, negative, boundary** scenarios.
* Validate **eligibility rules, tax deduction, fund balance updates, notifications**.

**Hands-on Example:**
Case: Age 65, withdraw \$20k.

* Expected: Tax deducted 15%, payment sent to bank, balance updated, email confirmation.
* Also tested negative: Age 40 → error “Not eligible before 60.”

---

## **34. You are asked to prioritize regression testing for a large release with 2000+ test cases. How do you approach it?**

**Answer:**

* Apply **risk-based prioritization**.
* Automate stable/repetitive cases.
* Execute smoke/regression packs in **phases**.

**Hands-on Example:**
2000 cases → reduced to:

* 400 high-risk → executed first.
* 300 automated overnight.
* Deferred 200 low-risk UI tests.
  Cut cycle time from 12 days → 5 days.

---

## **35. A defect raised during UAT is traced back to missed SIT coverage. How would you analyze and prevent this?**

**Answer:**

* Perform **RCA** → why was scenario not covered in SIT? (requirement gap, missed mapping, oversight).
* Update **RTM** and test cases.
* Strengthen SIT reviews to prevent similar misses.

**Hands-on Example:**
Defect: *Tax not applied for retirees above 65.*

* RCA: SIT cases didn’t include >65 scenario.
* Fix: Added age-based test cases + updated test review checklist.

---

## **36. During SIT, a third-party API service is unavailable. How do you proceed with testing?**

**Answer:**

* Use **mock services / stubs** to simulate API.
* Execute tests that don’t depend on live API.
* Document limitations and re-run once API is available.

**Hands-on Example:**
Payment Gateway API down.

* Created **mock response** (Approved/Declined).
* Validated claim settlement workflow up to payment trigger.
* Re-ran tests with live API before UAT.

---

## **37. You are testing in Agile, and requirements are frequently changing. How do you maintain regression coverage?**

**Answer:**

* Maintain **living regression suite** (update cases sprint by sprint).
* Automate stable cases early.
* Review backlog changes in sprint planning to update test pack.

**Hands-on Example:**
In **policy renewal sprints**, late fee rule changed twice.

* Updated Gherkin scenarios in Cucumber.
* Automated tests modified in same sprint.
* Regression suite remained aligned to latest business rules.

---

## **38. Your regression suite execution is taking 3 days, but business wants results in 24 hours. How do you optimize?**

**Answer:**

* Parallelize execution (Selenium Grid, Jenkins pipelines).
* Prioritize high-risk tests.
* Remove duplicates.
* Automate repetitive data creation.

**Hands-on Example:**
Regression of 1000 cases = 3 days.

* Split into **parallel jobs on 5 agents** → completed in 20 hrs.
* Automated login & policy creation → saved 6 hrs/day.

---

## **39. You are coordinating UAT for a wealth management portal. SMEs provide late feedback. How do you manage the cycle?**

**Answer:**

* Maintain a **UAT defect tracker**.
* Escalate delays in daily stand-ups.
* Prioritize SME feedback sessions.
* Provide QA assistance in logging issues.

**Hands-on Example:**
SMEs logged defects 3 days late.

* QA created **defect backlog dashboard** in JIRA.
* Organized **daily triage calls** with SMEs + Dev.
* Cleared 80% backlog in 1 week.

---

## **40. You are asked to design E2E test cases for a new financial product launch. Walk through your test design process.**

**Answer:**

1. Study product BRD (features, rules).
2. Define key workflows → onboarding, transactions, reporting.
3. Create **test scenarios** (happy, negative, boundary).
4. Build **traceability** with requirements.
5. Review with SMEs.

**Hands-on Example:**
New **retirement fund product**.

* Scenario: Member invests \$500 monthly for 10 years.
* Expected: Balance grows, annual statement correct, withdrawal after 60 allowed.
* Negative: Early withdrawal before 60 rejected.

---

## **41. How do you conduct root cause analysis when multiple SIT defects slip into UAT?**

**Answer:**

* Categorize UAT defects → requirement, test coverage, environment.
* Analyze test design gaps.
* Propose process improvements.

**Hands-on Example:**
UAT defects: missing compliance tax checks.

* RCA: SIT team not aware of updated tax rules.
* Fix: Mandatory **BA + QA walkthrough of CRs** before SIT start.

---

## **42. In Agile, a user story doesn’t have clear acceptance criteria. How do you proceed with test design?**

**Answer:**

* Raise clarification in backlog grooming.
* Collaborate with PO/BA to define acceptance criteria.
* If pending, create **assumption-based scenarios** and validate in sprint review.

**Hands-on Example:**
Story: *“Member should view statements online.”* → No criteria.

* Asked PO → clarified: Monthly, PDF download, email notification.
* Designed test cases accordingly.

---

## **43. You are handling UAT for regulatory compliance testing. What steps do you take to ensure 100% coverage?**

**Answer:**

* Map each compliance requirement to UAT test case.
* Engage SMEs for legal/regulatory input.
* Execute with audit logs for traceability.

**Hands-on Example:**
AML requirement: “Transactions >\$10k must trigger review.”

* UAT test: Create transaction of \$12k → verify alert raised, logged in compliance DB.
* Report included traceability evidence for audit.

---

## **44. You are asked to recommend a test methodology for a new ERP migration. Which would you choose and why?**

**Answer:**

* Choose **incremental integration + risk-based testing**.
* ERP migrations are complex → need data reconciliation, E2E workflows, regression.

**Hands-on Example:**
Migrating **Oracle ERP → SAP**.

* Used **data migration tests** + incremental E2E validation.
* Prioritized finance modules (invoices, GL) → compliance-critical.

---

## **45. You are managing regression in a hybrid Agile + Waterfall program. How do you synchronize testing activities?**

**Answer:**

* Agile → automate sprint regression packs.
* Waterfall → run structured regression before releases.
* Sync both via **shared regression repository**.

**Hands-on Example:**
Core insurance modules = Waterfall, new portal = Agile.

* Automated sprint packs from portal added into overall regression before release.
* Ensured combined testing across models.

---

## **46. Business SMEs want to conduct exploratory UAT instead of scripted. How do you balance both approaches?**

**Answer:**

* Prepare **baseline scripted scenarios** for traceability.
* Allow SMEs exploratory sessions to uncover usability issues.
* Document findings → log defects formally.

**Hands-on Example:**
SMEs explored **fund dashboard** and found usability issues (confusing labels).

* QA added exploratory findings + mapped them to requirements.
* Both scripted + exploratory outcomes captured.

---

## **47. You are performing E2E testing of an insurance premium calculation system. How do you ensure accuracy across modules?**

**Answer:**

* Validate premium at **UI, DB, and downstream systems**.
* Cross-check with actuarial formula.
* Run **boundary + negative cases**.

**Hands-on Example:**
Premium = Base × AgeFactor × SumAssured.

* UI showed \$100.
* DB entry = \$100.
* Invoice generated = \$100.
* Manual actuarial sheet validated = \$100.

---

## **48. During SIT, you discover multiple environment issues causing test delays. How do you escalate and report this?**

**Answer:**

* Maintain **environment defect log** separate from functional defects.
* Report % blocked cases daily.
* Escalate to infra team & PM.

**Hands-on Example:**
DB crashes blocked 30% tests.

* Reported: “300 cases planned, 90 blocked due to DB outage.”
* PM escalated → infra upgraded DB memory.

---

## **49. You are responsible for regression testing in a DevOps CI/CD pipeline. How do you ensure automation integrates with release cycles?**

**Answer:**

* Maintain regression suite in version control (Git).
* Integrate automation with Jenkins/Azure DevOps.
* Run tests on every build.
* Fail pipeline if P0/P1 tests fail.

**Hands-on Example:**
In **CI/CD**, each code push triggered:

* API regression (Postman).
* Selenium smoke tests.
* Results published in Allure → deployment blocked on failure.

---

## **50. You are asked to create a test exit report for SIT and UAT phases of a financial project. What key sections would you include?**

**Answer:**

* Scope executed.
* Test execution summary (% pass/fail/blocked).
* Defect summary (open/closed by severity).
* Requirement coverage.
* Risks & outstanding issues.
* Recommendation for release readiness.

**Hands-on Example:**
*Exit Report for SIT:*

* 1200 test cases executed (95% pass, 4% fail, 1% blocked).
* 20 defects open (0 critical).
* Requirement coverage = 98%.
* Recommendation: Move to UAT with 2 medium defects deferred.

---

Perfect 👍 Let’s move to **Skill 3: Domain Knowledge – BFSI, Insurance, Superannuation, Wealth Management** and expand **Q1–Q15 (Basic Questions)** with **descriptive answers + real-world BFSI/Insurance/Wealth examples**.

---

# **Skill 3: Domain Knowledge (Q1–Q15, Basic)**

---

## **1. What are the core modules in an insurance management system?**

**Answer:**
Typical modules:

* **Policy Administration** → Create, renew, cancel, endorsements.
* **Claims Management** → Intimation, adjudication, settlement.
* **Billing & Payments** → Premium invoicing, collection, refunds.
* **Underwriting** → Risk assessment, pricing.
* **Reinsurance** → Sharing risk with other insurers.
* **Reporting & Compliance** → Regulatory filings, MIS dashboards.

**Example:**
In a **Life Insurance system**, modules included: Policy Issuance, Premium Billing, Claims Payout, Agent Commissions, Regulatory Reports.

---

## **2. What is the difference between Life Insurance and General Insurance?**

**Answer:**

* **Life Insurance:** Covers life of the insured → payout on death or maturity. Long-term, savings/investment element.
* **General Insurance:** Covers assets, health, liability, property → short-term, usually 1 year.

**Example:**

* Life → Term Insurance, Endowment Plans, Retirement Plans.
* General → Health Insurance, Car Insurance, Home Insurance.

---

## **3. Explain the concept of premium in insurance.**

**Answer:**

* **Premium** = price paid by customer to insurer for risk coverage.
* Calculated using underwriting rules: **Base rate × Risk factors (age, health, sum assured, term, occupation)**.

**Example:**
Policy = \$100,000 coverage, Term = 20 years, Age = 30.
Premium = \$500/year.
If Age = 50 → Premium = \$1200/year (higher risk).

---

## **4. What is the difference between insured, proposer, and beneficiary in insurance?**

**Answer:**

* **Insured:** Person whose life/asset is covered.
* **Proposer (Policyholder):** Person who purchases and owns the policy.
* **Beneficiary (Nominee):** Person entitled to payout/benefit.

**Example:**
Father buys life insurance for himself → Proposer = Insured = Father, Beneficiary = Mother/Child.
Company buys group health → Proposer = Company, Insured = Employees.

---

## **5. What is underwriting in insurance?**

**Answer:**
Underwriting = Risk assessment process used by insurers to decide:

* Accept/reject application.
* Decide premium rate.
  Factors: Age, medical history, occupation, lifestyle, sum assured.

**Example:**

* 25-year-old, healthy, non-smoker → Low risk → Premium \$400/year.
* 55-year-old, smoker, health issues → High risk → Premium \$1500/year.

---

## **6. What are common types of insurance claims?**

**Answer:**

* **Life claim:** Death, maturity.
* **Health claim:** Hospitalization, surgery.
* **Motor claim:** Accident, theft.
* **Property claim:** Fire, natural disaster.

**Example:**
Motor Insurance Claim → Accident reported → Vehicle inspected → Claim approved → Repair cost reimbursed.

---

## **7. Explain policy renewal and lapse in insurance.**

**Answer:**

* **Renewal:** Policy extended by paying premium before due date.
* **Lapse:** Policy terminates if premium not paid → no coverage.
* Some policies allow **grace period** (e.g., 30 days).

**Example:**
Health Insurance premium due 30-Sep. If paid before → policy renewed. If unpaid by 30-Oct → Policy lapses → claim rejected.

---

## **8. What is a superannuation fund?**

**Answer:**

* Retirement benefit fund maintained by employer for employees.
* Contributions made by both employer & employee.
* Payouts at retirement, death, or withdrawal after minimum service.

**Example:**
Employer contributes 10% of salary into superannuation. On retirement, employee gets **lump sum or annuity**.

---

## **9. Explain the difference between Pension and Provident Fund.**

**Answer:**

* **Pension (Superannuation):** Regular payments after retirement, often managed by employer/insurance company.
* **Provident Fund (PF):** Lump sum payout (employee + employer contributions + interest).

**Example:**

* Superannuation: Retired employee gets monthly \$1000 pension.
* PF: Employee withdraws \$50,000 lump sum after 20 years.

---

## **10. What is NAV in Wealth Management?**

**Answer:**

* **NAV (Net Asset Value)** = Value of mutual fund/unit trust per unit.
* Formula: (Total assets – Liabilities) / Number of units.

**Example:**
Mutual Fund Assets = \$10M, Liabilities = \$1M, Units = 900,000.
NAV = (10M – 1M) / 900,000 = \$10 per unit.

---

## **11. What are KYC requirements in BFSI domain?**

**Answer:**

* **KYC (Know Your Customer):** Regulatory requirement to prevent fraud, money laundering.
* Requires proof of identity, address, age, income.

**Example:**

* Documents: Passport, Driving License, Utility Bill.
* In testing: Validate DOB < 18 → reject account creation.

---

## **12. Explain AML (Anti-Money Laundering) in BFSI.**

**Answer:**

* Regulatory framework to detect, prevent illegal money transfers.
* Systems flag suspicious transactions (unusually high, frequent).

**Example:**
Transaction > \$10,000 in a single day → AML alert raised.
Test case: Deposit \$12,000 cash → Alert generated in AML system.

---

## **13. What is risk profiling in Wealth Management?**

**Answer:**

* Process of assessing customer’s **risk tolerance** before investment.
* Categories: Conservative, Moderate, Aggressive.

**Example:**

* Customer age 65, retired → Conservative profile → bonds/fixed deposits.
* Customer age 30, high income → Aggressive profile → equities, mutual funds.

---

## **14. What are the common types of financial products in Wealth Management?**

**Answer:**

* **Equities (Shares)**.
* **Mutual Funds / ETFs.**
* **Bonds/Debt instruments.**
* **Pension/Retirement funds.**
* **Derivatives (options, futures).**

**Example:**
Customer invests in:

* 60% Mutual Funds, 30% Bonds, 10% Stocks → Balanced portfolio.

---

## **15. What is a claim ratio in Insurance? Why is it important?**

**Answer:**

* **Claim Ratio = (Claims Paid / Premium Collected) × 100**.
* Indicates insurer’s financial health & risk exposure.

**Example:**
Insurer collected \$1M premium, paid \$600K claims.
Claim Ratio = (600K / 1M) × 100 = **60%**.
Higher ratio = higher risk, lower profitability.

---

Perfect 👍 Let’s continue with **Skill 3: Domain Knowledge – BFSI, Insurance, Superannuation, Wealth Management (Advanced Q16–Q30)**.
These are **deeper questions with descriptive answers + BFSI/Insurance/Superannuation/Wealth Management examples**.

---

# **Skill 3: Domain Knowledge – Advanced (Q16–Q30)**

---

## **16. How do you test regulatory compliance in insurance and BFSI systems?**

**Answer:**

* Identify regulatory requirements (e.g., **IRDAI in India, SEC/FINRA in US, APRA in Australia**).
* Map compliance rules → requirements → test cases.
* Validate system behavior against compliance (AML alerts, tax deductions, solvency).
* Maintain audit logs for traceability.

**Example:**
AML Rule → Any transaction > \$10,000 flagged.

* Test case: Deposit \$12,000 → AML alert raised.
* Audit report checked → Transaction flagged, assigned case ID.

---

## **17. How do you validate premium calculation logic in insurance systems?**

**Answer:**

* Collect premium formula from **actuarial team**.
* Build **reference calculator (Excel/SQL script)**.
* Compare system output vs expected calculation.
* Test boundary values (age, sum assured, term).

**Example:**
Formula: Premium = Base × AgeFactor × SumAssured.

* Age 30, SumAssured \$100K → Expected \$500.
* Age 60, SumAssured \$100K → Expected \$1200.
* Automated script compared 1000 policies → 100% matched.

---

## **18. How do you ensure accuracy in financial reporting modules?**

**Answer:**

* Validate data source → reports fetch correct DB tables.
* Perform **reconciliation** between report output and DB.
* Test aggregation rules (totals, averages).
* Validate formatting & compliance reporting.

**Example:**
Monthly premium collection report:

* DB sum = \$5,000,000.
* Report displayed \$5,000,000.
* Cross-check by customer segments → matched.

---

## **19. How do you test wealth management portfolio performance calculations?**

**Answer:**

* Validate asset allocation (equities, bonds, funds).
* Verify NAV calculations, returns (IRR, CAGR).
* Simulate market fluctuations → validate portfolio value updates.

**Example:**
Portfolio = 1000 mutual fund units, NAV = \$10 → \$10,000.

* NAV increases to \$11 → Portfolio = \$11,000.
* Report validated → correct % gain = 10%.

---

## **20. How do you test superannuation contribution rules?**

**Answer:**

* Validate employer vs employee contribution % split.
* Check eligibility (min service years, age restrictions).
* Validate tax treatment & withdrawal rules.

**Example:**
Rule: Employer contributes 10%, Employee 5%.

* Salary = \$10,000.
* Expected = \$1000 + \$500 = \$1500 contribution.
* System credited correct values → verified in DB & reports.

---

## **21. What are common integration points in BFSI systems, and how do you test them?**

**Answer:**

* **CRM ↔ Core Insurance.**
* **Payments ↔ Billing.**
* **AML ↔ Core Banking.**
* **Regulatory Reporting ↔ Data Warehouse.**
  Testing approach: API calls, DB reconciliation, mock services.

**Example:**
Policy created in CRM → Policy number generated in Core Insurance.

* Verified CRM vs Core DB entries → identical.
* Payment made → confirmed in Billing system.

---

## **22. How do you test claim adjudication workflows?**

**Answer:**

* Validate rules: eligibility, coverage amount, exclusions.
* Test adjudication stages: Submitted → Under Review → Approved/Rejected.
* Validate partial payments & rejections.

**Example:**
Claim = \$5000 hospitalization, Policy covers 80%.

* Expected payout = \$4000.
* Verified payout in Payments module + notification sent.

---

## **23. How do you handle test data for long-term financial products (e.g., 20-year life insurance policies)?**

**Answer:**

* Create **synthetic long-term policies** with backdated start dates.
* Use **time-travel simulations** (date override).
* Validate renewal, maturity, bonus accruals.

**Example:**
Policy start date: 2005, term = 20 years.

* Current date simulated = 2025.
* Expected → Policy matured, payout triggered.
* Verified payout in DB + reports.

---

## **24. How do you test tax deduction and reporting in BFSI projects?**

**Answer:**

* Validate tax rules (country-specific).
* Check deduction at transaction time.
* Validate tax reporting formats (Regulator/Authority).

**Example:**
Superannuation withdrawal \$20,000, Tax rate = 15%.

* Expected tax = \$3000.
* Net payout = \$17,000.
* Verified tax entry in DB + regulator tax report generated.

---

## **25. How do you test financial data migration projects?**

**Answer:**

* Validate **record count match** (source vs target).
* Field-to-field mapping validation.
* Check calculated fields (e.g., maturity amount).
* Perform reconciliation reports.

**Example:**
Migrating 1M policies from Mainframe → Oracle.

* Record count: 1M source = 1M target.
* Spot check 100 random policies → Premium, DOB, Coverage matched.

---

## **26. How do you test real-time payment transactions in BFSI?**

**Answer:**

* Validate authorization flow (request → approval → response).
* Test retries for failed transactions.
* Validate security (PCI compliance, masking card data).

**Example:**
\$100 payment via Credit Card → Payment Gateway response “Approved.”

* Verified DB → Payment posted.
* Reconciliation report → matched settlement.

---

## **27. How do you test reporting systems like Data Warehouse/BI in BFSI?**

**Answer:**

* Validate ETL jobs (extract, transform, load).
* Check record count, field mappings.
* Validate KPIs in BI dashboards.

**Example:**
ETL loads policy data nightly.

* Source DB = 500K records.
* Target warehouse = 500K records.
* Premium totals matched between both → validated reports.

---

## **28. How do you test exception flows in BFSI applications?**

**Answer:**

* Identify alternate scenarios (network failure, insufficient balance, expired policy).
* Simulate exceptions using stubs/mocks.
* Validate error handling & recovery.

**Example:**
Premium payment with insufficient balance.

* Expected: Payment declined, Policy status unchanged, Notification “Payment Failed.”
* System behavior validated end-to-end.

---

## **29. How do you ensure test coverage for compliance audits in BFSI?**

**Answer:**

* Map compliance requirements → test cases (RTM).
* Ensure audit logs captured for all transactions.
* Maintain evidence (screenshots, DB queries, reports).

**Example:**
Regulation: “All transactions >\$10k reported to regulator.”

* Test case executed \$12k deposit.
* Verified → Alert raised + entry logged in Compliance DB.
* Report submitted for audit sign-off.

---

## **30. How do you test portfolio rebalancing in wealth management systems?**

**Answer:**

* Validate asset allocation before/after rebalance.
* Test rules (e.g., maintain 60% equities, 40% bonds).
* Verify transaction logs for buy/sell orders.

**Example:**
Portfolio: 70% equities, 30% bonds.

* Rule = 60/40.
* Rebalance: Sell equities, buy bonds → achieved 60/40 ratio.
* Reports matched rebalanced portfolio values.

---

Excellent 👍 Let’s complete **Skill 3: Domain Knowledge – Scenario-based Q31–Q50** with **detailed explanations + real-world BFSI/Insurance/Superannuation/Wealth examples**.

---

# **Skill 3: Domain Knowledge – Scenario-based (Q31–Q50)**

---

## **31. You are testing a new life insurance product launch. How would you validate it end-to-end?**

**Answer:**

* Review product rules (premium, term, benefits).
* Create test data across **age groups, sums assured, terms**.
* Validate policy issuance, premium billing, claim settlement.
* Check integration with CRM, Billing, Reinsurance.

**Example:**
Product: “20-year Term Life with Critical Illness Rider.”

* Age 25, Sum = \$100K → Premium \$500.
* Issued successfully, premium billed monthly.
* Tested claim after 10 years → payout triggered + rider benefit applied.

---

## **32. A regulatory change introduces new GST/VAT rates on premiums. How would you test this?**

**Answer:**

* Validate **premium + tax calculations** pre/post rule change.
* Test **renewals before vs after tax change date**.
* Verify **invoices + reports** reflect correct tax.

**Example:**
Old tax = 10%, New = 12% from April 1.

* Policy billed March 31 → \$1000 + \$100 tax.
* Policy billed April 1 → \$1000 + \$120 tax.
* Checked DB + Invoice + Compliance Report.

---

## **33. You are testing a pension fund withdrawal system. How do you cover all scenarios?**

**Answer:**

* Cover **full vs partial withdrawal**.
* Validate **eligibility (age, service years)**.
* Check **tax rules** and **payout method** (bank transfer).

**Example:**

* Age 65, Partial withdrawal \$20K → Allowed, Tax deducted 15%.
* Age 45, Withdrawal → Error “Not Eligible.”
* DB + Statement verified.

---

## **34. During SIT, you notice mismatched values between CRM and Core Insurance systems. How do you investigate?**

**Answer:**

* Compare DB entries in both systems.
* Trace API/middleware logs.
* Check mapping document.
* Log defect with evidence.

**Example:**
CRM → Policy Premium \$500.
Core → Premium \$480.

* Found mapping error in middleware → fix applied, retested → matched \$500.

---

## **35. You are asked to test an AML (Anti-Money Laundering) alert system. How do you approach it?**

**Answer:**

* Identify AML rules (e.g., >\$10k transaction flagged).
* Simulate transactions below, equal, above threshold.
* Validate alerts created in AML DB and case management tool.

**Example:**

* Deposit \$5000 → No alert.
* Deposit \$12,000 → Alert raised in AML system, case assigned.
* Verified AML report submission.

---

## **36. A client raises a defect that claim settlement took longer than SLA. How do you test and verify SLA compliance?**

**Answer:**

* Review SLA (e.g., claim settlement within 7 days).
* Execute workflow → track timestamps.
* Validate reports show SLA adherence.

**Example:**
Claim submitted Jan 1, approved Jan 5, settled Jan 6 → SLA met (≤7 days).
Claim submitted Feb 1, settled Feb 12 → SLA breach logged.

---

## **37. You are testing integration between a fund management system and reporting system. How do you ensure reconciliation?**

**Answer:**

* Match **record count and totals** between both systems.
* Validate transaction details (ID, amount, date).
* Test failure scenarios (missing records).

**Example:**
Fund DB = 100,000 transactions, Total = \$50M.
Report DB = 100,000 transactions, Total = \$50M → Passed.
Tested with missing 1 transaction → Report flagged exception.

---

## **38. A policyholder disputes that the maturity payout is incorrect. How would you validate system calculation?**

**Answer:**

* Retrieve policy details (sum assured, bonus rates, term).
* Recalculate manually using actuarial formula.
* Compare vs system payout.

**Example:**
Policy Sum = \$50K, Bonus Rate = 5%, Term = 10 yrs.
Manual Calc = \$50K + (\$50K × 5% × 10) = \$75K.
System payout = \$74K → Defect logged.

---

## **39. You are testing investment portfolio rebalancing. What are your key test cases?**

**Answer:**

* Validate pre/post allocation percentages.
* Verify buy/sell transactions logged correctly.
* Check portfolio statements updated.

**Example:**
Portfolio: 70% equity, 30% bonds.
Rule = 60/40.
System sold \$10K equity, bought \$10K bonds → Achieved 60/40.
Statement matched.

---

## **40. You are asked to test superannuation rollover to another provider. How do you cover this?**

**Answer:**

* Validate rollover request initiation.
* Test **fund transfer to target provider**.
* Confirm deductions (tax/charges).
* Ensure statement update.

**Example:**
\$50K rollover requested → \$500 charge applied → \$49,500 transferred.
Verified → Source DB debit, Target DB credit.

---

## **41. A new feature allows customers to download statements online. How would you test it?**

**Answer:**

* Validate **download options (PDF, Excel)**.
* Check data accuracy (balances, transactions).
* Test security (only authorized user can access).

**Example:**
Downloaded Jan Statement → PDF total = \$2000.
Cross-verified DB = \$2000.
Attempted unauthorized download → Access denied.

---

## **42. During UAT, business SMEs find system not user-friendly. How do you test usability?**

**Answer:**

* Conduct **usability tests** (navigation, readability, labels).
* Gather SME feedback.
* Validate against **UX best practices**.

**Example:**
Superannuation portal → Menu “Rollover” was hidden under “Miscellaneous.”
SMEs suggested direct menu → raised as usability defect.

---

## **43. You are testing compliance reporting to regulator. What is your validation approach?**

**Answer:**

* Validate **report format** as per regulator.
* Ensure data correctness.
* Check submission logs.

**Example:**
Regulator requires “Transactions >\$10K.”
Generated compliance report → \$12K transaction included.
Validated XML schema before submission.

---

## **44. A client complains about duplicate policy records. How do you test to catch such issues?**

**Answer:**

* Test with **same customer details multiple times**.
* Validate system enforces **unique constraints**.
* Run DB queries for duplicates.

**Example:**
Created policy twice with same SSN.

* Expected → Error “Policy already exists.”
* System allowed duplicate → logged as defect.

---

## **45. You are testing refunds in case of policy cancellation. How do you validate it?**

**Answer:**

* Validate refund rules (prorated, cancellation fee).
* Check DB + Payment Gateway logs.
* Ensure statement update.

**Example:**
Annual premium = \$1200.
Cancelled after 3 months.
Expected refund = \$1200 × 9/12 = \$900.
Verified refund credited to customer bank.

---

## **46. You are testing financial dashboards for wealth managers. What validations would you perform?**

**Answer:**

* Verify **real-time updates** (NAV, returns).
* Validate graphs/tables match DB values.
* Test filters (date range, asset type).

**Example:**
Dashboard shows Portfolio Value = \$50K.
DB query = \$50,050 → mismatch defect logged.

---

## **47. You are testing loan disbursement from a core banking system. What is your test strategy?**

**Answer:**

* Validate loan approval rules.
* Disbursement process → credit to customer account.
* Validate interest calculation, EMI schedule.

**Example:**
Loan = \$10,000 @ 10% interest, 12 months.
EMI = \$879.
Verified account credited \$10,000, EMI schedule auto-created.

---

## **48. You are testing payment reversals after a failed insurance premium transaction. How do you validate it?**

**Answer:**

* Simulate failure (timeout, declined card).
* Verify payment reversal logs.
* Check no duplicate debits.

**Example:**
\$500 premium payment declined by bank.

* Expected: No debit in customer account.
* Verified → Reversal transaction logged in DB + no invoice generated.

---

## **49. You are assigned to test data masking in reports for compliance. What would you validate?**

**Answer:**

* Check **PII data (SSN, DOB, Account No.)** masked in reports/logs.
* Validate only authorized roles see full details.

**Example:**
Report for customer service: Account = XXXX5678.
Admin report: Full account number 12345678.
Verified masking works correctly.

---

## **50. You are asked to validate performance of claims processing during peak load. How would you test it?**

**Answer:**

* Simulate load (JMeter, LoadRunner) → 1000 claims/hour.
* Measure response time, throughput.
* Validate SLA compliance.

**Example:**
Requirement: 95% claims processed < 2 sec.
Load Test: 10,000 claims simulated.
Result: Avg response = 1.8 sec → SLA met.

---

Perfect 👍 Let’s begin **Skill 4: API & Web Services Testing (Q1–Q15, Basic)** with **descriptive answers + real-world BFSI/Insurance/Wealth examples**.

---

# **Skill 4: API & Web Services Testing – Basic (Q1–Q15)**

---

## **1. What is an API, and why is it important in BFSI/Insurance applications?**

**Answer:**

* **API (Application Programming Interface):** A set of protocols and methods that allow applications to communicate.
* Importance in BFSI: Enables integration between core banking, insurance, payments, CRM, and third-party systems.

**Example:**
Insurance portal calls **Premium Calculator API** → returns premium amount in real-time for given age and sum assured.

---

## **2. What are SOAP and REST APIs?**

**Answer:**

* **SOAP (Simple Object Access Protocol):** Uses XML, highly structured, standardized, supports security standards → widely used in legacy BFSI.
* **REST (Representational State Transfer):** Uses HTTP methods (GET, POST, PUT, DELETE), supports JSON/XML, lightweight → used in modern digital apps.

**Example:**

* SOAP: Legacy insurance claim submission service.
* REST: Wealth management mobile app fetching portfolio balance via JSON.

---

## **3. What are common HTTP methods used in API testing?**

**Answer:**

* **GET:** Retrieve data.
* **POST:** Create new record.
* **PUT:** Update record.
* **DELETE:** Remove record.

**Example:**

* GET → `/api/policies/12345` → Retrieve policy details.
* POST → `/api/claims` → Submit a new insurance claim.

---

## **4. What is the difference between request and response in an API call?**

**Answer:**

* **Request:** Sent by client to API endpoint with method, headers, body.
* **Response:** API reply with status code, body, headers.

**Example:**

* Request: `POST /api/withdrawal { "memberId": 1001, "amount": 5000 }`
* Response: `200 OK { "status": "Approved", "balance": 10000 }`

---

## **5. What are API status codes, and why are they important?**

**Answer:**

* Status codes indicate outcome of API call.
* Common codes:

  * **200 OK** → Success.
  * **400 Bad Request** → Invalid input.
  * **401 Unauthorized** → Authentication failed.
  * **404 Not Found** → Resource missing.
  * **500 Internal Server Error** → Server issue.

**Example:**
Testing Premium API with invalid DOB → Response `400 Bad Request "Invalid Date"`.

---

## **6. What tools do you use for API testing?**

**Answer:**

* **Postman** → Manual API testing.
* **SOAPUI** → SOAP/REST automation.
* **JMeter** → Performance API testing.
* **Newman** → CI/CD execution of Postman collections.

**Example:**
Used **Postman** to test REST API `/api/fund/withdrawal`.

* Input valid member → Success response.
* Input invalid member → Error response.

---

## **7. What is WSDL in SOAP web services?**

**Answer:**

* **WSDL (Web Services Description Language):** XML document describing SOAP service (operations, inputs, outputs, endpoints).
* Acts as a contract for client-server interaction.

**Example:**
Insurance Claim SOAP service WSDL: Defines operations like `SubmitClaim`, `GetClaimStatus`.

---

## **8. What is JSON, and why is it widely used in APIs?**

**Answer:**

* **JSON (JavaScript Object Notation):** Lightweight data-interchange format (key-value pairs).
* Benefits: Easy to read, faster parsing, widely supported in web/mobile apps.

**Example:**
Policy API response in JSON:

```json
{
  "policyId": "P12345",
  "premium": 1200,
  "status": "Active"
}
```

---

## **9. How do you validate API response data during testing?**

**Answer:**

* Check **status code**.
* Validate **response schema** (JSON/XML).
* Verify **data accuracy** vs DB.
* Check **performance (response time)**.

**Example:**
Withdrawal API:

* Expected balance after withdrawal = DB balance – amount.
* API Response = \$15,000.
* DB Query = \$15,000 → Passed.

---

## **10. What is API authentication, and what types are common in BFSI?**

**Answer:**

* Authentication ensures only authorized clients access API.
* Common types:

  * **Basic Auth** (username/password).
  * **OAuth 2.0** (token-based).
  * **API Keys**.
  * **Mutual SSL/TLS**.

**Example:**
Wealth management API used **OAuth2 token**. Without token → `401 Unauthorized`. With valid token → Success.

---

## **11. How do you test negative scenarios for APIs?**

**Answer:**

* Invalid input values.
* Missing mandatory fields.
* Invalid authentication tokens.
* Exceeding limits.

**Example:**
Submit claim API → Missing `policyId`.

* Response = `400 Bad Request "PolicyId required"`.

---

## **12. What is schema validation in API testing?**

**Answer:**

* Schema defines structure (fields, data types, mandatory fields).
* Validation ensures response follows defined schema.

**Example:**
Premium API schema requires → `policyId (string)`, `premium (number)`.

* Response without `premium` → Schema validation failed.

---

## **13. What is the difference between synchronous and asynchronous APIs?**

**Answer:**

* **Synchronous:** Immediate response after request.
* **Asynchronous:** Request accepted, processing done later, result retrieved separately (callback, polling, message queue).

**Example:**

* Sync: Get policy details API → instant response.
* Async: Claim settlement API → request submitted, result available later via callback.

---

## **14. What are common challenges in API testing in BFSI projects?**

**Answer:**

* **Complex integrations** across multiple systems.
* **Data sensitivity** (PII, financial).
* **Third-party dependency** (payment gateways).
* **Frequent API changes** → test maintenance overhead.

**Example:**
During SIT → Payment API was down, testing delayed. Used **mock services** until real API available.

---

## **15. How do you use Postman for API testing?**

**Answer:**

* Import API collection.
* Configure environment variables (base URL, auth tokens).
* Send requests, validate responses.
* Create automated tests using JavaScript snippets.
* Export to **Newman** for CI/CD runs.

**Example:**
In Postman:

* Tested `GET /api/policies/12345`.
* Validated response status = `200`, field `policyStatus = Active`.
* Wrote Postman test script:

```js
pm.test("Policy is Active", function () {
  pm.expect(pm.response.json().status).to.eql("Active");
});
```

---

Perfect 👍 Now let’s expand **Skill 4: API & Web Services Testing – Advanced (Q16–Q30)** with **descriptive answers + BFSI/Insurance/Superannuation/Wealth examples**.

---

# **Skill 4: API & Web Services Testing – Advanced (Q16–Q30)**

---

## **16. How do you validate end-to-end workflows using APIs in BFSI projects?**

**Answer:**

* Chain multiple API calls to simulate a full workflow.
* Validate request/response consistency between steps.
* Cross-check DB and downstream systems.

**Example:**
*Insurance Claim Workflow:*

1. `POST /claim/initiate` → Claim ID generated.
2. `PUT /claim/submitDocs` → Documents uploaded.
3. `GET /claim/status` → Status updated to “Under Review.”
   Verified in DB + CRM system → Claim ID consistent.

---

## **17. How do you handle test data setup for API testing in BFSI applications?**

**Answer:**

* Use **API stubs** to create test data.
* Create synthetic customer/policy data in DB.
* Mask PII data when reusing production-like data.

**Example:**
Testing Loan API required valid customers with active accounts.

* Used `POST /customer/create` → new test customer.
* Linked policy → executed loan disbursement API.

---

## **18. How do you automate API testing in CI/CD pipelines?**

**Answer:**

* Maintain API collections (Postman/SOAPUI).
* Execute via CLI tools (Newman, Maven).
* Integrate into Jenkins/Azure DevOps pipelines.
* Fail builds if critical API tests fail.

**Example:**
In **Jenkins**, pipeline included:

* `mvn test` → Runs REST-assured tests.
* Generates HTML reports.
* Deployment blocked if >2 critical API tests failed.

---

## **19. How do you perform performance testing of APIs?**

**Answer:**

* Use tools like JMeter/LoadRunner.
* Simulate concurrent requests (100s or 1000s).
* Measure response time, throughput, error rate.

**Example:**
Superannuation withdrawal API load test:

* 1000 concurrent users.
* SLA = 95% responses < 2 sec.
* JMeter results → Avg 1.8 sec, Pass 98% → SLA met.

---

## **20. How do you test API security in financial applications?**

**Answer:**

* Validate authentication (OAuth, JWT).
* Check authorization (role-based access).
* Test for vulnerabilities (SQL injection, data exposure).
* Verify transport security (HTTPS, TLS).

**Example:**
Policy API:

* With valid OAuth token → success.
* Without token → 401 Unauthorized.
* Tried SQL injection `policyId=123 OR 1=1` → API rejected input → Secure.

---

## **21. How do you test API error handling?**

**Answer:**

* Send invalid requests.
* Check for meaningful error messages.
* Validate status codes.
* Ensure no sensitive info is leaked.

**Example:**
Withdrawal API → Request without `memberId`.

* Response: `400 Bad Request "MemberId required"`.
* Verified no system crash, clear message provided.

---

## **22. How do you perform contract testing for APIs?**

**Answer:**

* Validate API against contract (Swagger/OpenAPI for REST, WSDL for SOAP).
* Ensure all endpoints, fields, data types match.
* Automate schema validation.

**Example:**
Premium Calculator API contract = `age (int), sumAssured (decimal)`.

* Sent age as “abc” → Rejected.
* Schema validation flagged mismatch → Defect logged.

---

## **23. How do you test backward compatibility when APIs are versioned?**

**Answer:**

* Execute old test cases on new version.
* Verify old clients still work.
* Validate deprecated fields still accepted (if backward supported).

**Example:**
Claim API v1 → Used `claimId`.
Claim API v2 → Uses `claimReference`.

* Tested old client with v2 → still worked (server mapped claimId).

---

## **24. How do you test asynchronous APIs?**

**Answer:**

* Send request → Check if acknowledgement received.
* Poll status API until result ready OR check callback queue.
* Validate processing logs.

**Example:**
Claim settlement API (async).

* Submitted request → Response = “Processing.”
* After 5 mins, polled `GET /claim/status` → Status = “Settled.”

---

## **25. How do you test API pagination and filtering?**

**Answer:**

* Validate `limit`, `offset`, `page` parameters.
* Test filters (date range, customer type).
* Verify results count and ordering.

**Example:**
Transactions API:

* `GET /transactions?page=1&limit=10` → 10 results.
* `GET /transactions?date=2024-01-01` → Only that date’s results returned.

---

## **26. How do you simulate third-party API unavailability during SIT?**

**Answer:**

* Use **mock servers** or **stubs**.
* Configure timeouts to test retry logic.
* Validate system handles failures gracefully.

**Example:**
Payment API down → Created mock response: `{ "status": "Declined" }`.

* Tested insurance portal → Showed “Payment Failed, please retry.”

---

## **27. How do you validate data consistency between API response and backend DB?**

**Answer:**

* Execute API call.
* Query backend DB for same record.
* Compare both values.

**Example:**
API `/policy/12345` → Response premium = \$500.
DB query `select premium from Policy where id=12345` → \$500.
Matched = Passed.

---

## **28. How do you handle API testing in microservices architecture?**

**Answer:**

* Test individual microservices APIs.
* Validate service-to-service communication.
* Use **service virtualization** for dependencies.
* Ensure resilience (circuit breakers, retries).

**Example:**
Insurance app microservices: Policy, Billing, Claims.

* Policy API created policy.
* Billing API auto-generated invoice.
* Claims API linked to policy → Verified all worked together.

---

## **29. How do you validate API logging and monitoring?**

**Answer:**

* Ensure all API calls logged with timestamp, request ID.
* Validate error logs contain failure details.
* Check monitoring dashboards (Splunk, ELK, AppDynamics).

**Example:**
Claim API failure log in ELK:

* Request ID: 1234, Error: Invalid Policy ID.
* Cross-verified log entry matched Postman request.

---

## **30. How do you handle version control and documentation for API test cases?**

**Answer:**

* Maintain API test scripts in Git/Bitbucket.
* Version align with API versioning.
* Document in Confluence/JIRA with endpoint details.
* Use Swagger/Postman collections for reference.

**Example:**
Claim API v1.1 introduced new field `claimType`.

* Updated test scripts in Git branch v1.1.
* Updated Postman collection & Confluence docs.

---

Perfect 👍 Let’s wrap up **Skill 4: API & Web Services Testing** with **Scenario-based Q31–Q50**.
I’ll give **descriptive answers + BFSI/Insurance/Superannuation/Wealth examples** for each.

---

# **Skill 4: API & Web Services Testing – Scenario-based (Q31–Q50)**

---

## **31. During SIT, the Payment Gateway API frequently times out. How do you ensure business testing continues?**

**Answer:**

* Configure **mock API/stub** with predefined responses (success/fail).
* Continue functional testing with mocks.
* Log integration issue separately and rerun with real API once stable.

**Example:**
Premium payment → API down.

* Stub returned `{ "status": "Approved" }`.
* Tested invoice + policy activation workflows.
* Retested with real gateway before UAT.

---

## **32. A customer reports incorrect balance shown in mobile app vs API. How do you investigate?**

**Answer:**

* Call API directly (Postman) → compare balance.
* Query backend DB.
* Trace logs for rounding, caching issues.

**Example:**
App shows \$9,800, API response = \$10,000, DB = \$10,000.
→ Bug in **mobile UI rounding logic**. API validated correct.

---

## **33. You are testing a claim settlement API that integrates with multiple systems. How do you ensure data consistency?**

**Answer:**

* Execute API → track claim ID.
* Verify same ID across Core Insurance, CRM, Payment DB.
* Validate claim amount matches in all systems.

**Example:**
Claim ID = CLM123.

* Core: \$5000.
* CRM: \$5000.
* Payment: \$5000.
  Consistency check passed.

---

## **34. How do you test rate-limiting (throttling) of APIs in BFSI systems?**

**Answer:**

* Send **burst of requests** (e.g., 100/sec).
* Validate API rejects requests after threshold with `429 Too Many Requests`.
* Ensure retry works after cooldown.

**Example:**
Fund Transfer API limit = 50 requests/min.

* Sent 60 → 10 failed with `429`.
* Retried after 1 min → passed.

---

## **35. You are asked to validate API integration for superannuation rollover between providers. What would you test?**

**Answer:**

* Initiate rollover request → verify acknowledgment.
* Validate debit from source, credit in target.
* Confirm reporting entries.

**Example:**
API Response: `{ "status": "Success", "amount": 50000 }`.
DB Source: –\$50K, DB Target: +\$50K → Matched.

---

## **36. How do you test negative flows in wealth management portfolio APIs?**

**Answer:**

* Invalid portfolio ID.
* Negative/zero investment amount.
* Unauthorized role attempting trade.

**Example:**
Request: `POST /portfolio/trade { "amount": -1000 }`.
Response: `400 Bad Request "Invalid Amount"`.

---

## **37. You are asked to validate response times of real-time APIs under peak load. How do you test?**

**Answer:**

* Simulate concurrent users with JMeter.
* Measure 95th percentile response time.
* Compare vs SLA.

**Example:**
Loan eligibility API SLA = <2s.

* Load Test 1000 users.
* Result: Avg = 1.7s, 97% requests < 2s → SLA met.

---

## **38. A defect is logged where API response returns extra fields not in contract. How do you handle it?**

**Answer:**

* Compare response vs OpenAPI/Swagger schema.
* Confirm if extra field is required or mistake.
* Log as defect if undocumented.

**Example:**
Claim API expected `{ claimId, amount }`.
Response: `{ claimId, amount, internalCode }`.
→ Defect logged → field removed.

---

## **39. You are testing a funds transfer API. How do you ensure no duplicate transactions occur?**

**Answer:**

* Test **idempotency** (unique transaction ID).
* Send same request twice → Only one transfer should process.

**Example:**
Sent transfer with `txnId=123`.

* First call: Success.
* Second call: Response `Duplicate Request`.
  DB → Only one debit.

---

## **40. How do you validate API versioning when multiple clients consume different versions?**

**Answer:**

* Test v1 and v2 endpoints separately.
* Validate backward compatibility.
* Ensure deprecation warnings.

**Example:**
Policy API v1 → returns `policyId`.
v2 → returns `policyReference`.
Tested both → v1 still works for legacy apps.

---

## **41. During UAT, SMEs say APIs don’t support required filtering. How do you handle this?**

**Answer:**

* Validate API contract for filter support.
* Raise enhancement/change request if missing.
* Provide SQL/DB workaround in meantime.

**Example:**
Transaction API lacked `dateRange` filter.

* SME requested → Logged CR.
* QA used DB queries to support UAT temporarily.

---

## **42. How do you ensure security of PII data in API responses?**

**Answer:**

* Validate masking/encryption in responses.
* Verify role-based access.
* Test unauthorized access attempts.

**Example:**
Customer API response for CSR: `SSN=XXX-XX-6789`.
For Admin role: Full SSN visible.
→ Security verified.

---

## **43. A third-party credit bureau API is unstable. How do you proceed with SIT?**

**Answer:**

* Use **mock responses** for credit score.
* Test internal workflows with stubs.
* Log dependency as SIT risk.

**Example:**
Loan approval API required credit bureau.
Stub returned score=750.
→ Loan approved, tested downstream flows.

---

## **44. How do you validate pagination APIs in reporting modules?**

**Answer:**

* Check record count per page.
* Ensure no duplicates/missing records.
* Validate next/previous links.

**Example:**
Transactions API: `limit=10`.

* Page1 → 1–10.
* Page2 → 11–20.
  No overlap, total count correct.

---

## **45. You are testing insurance premium API. Business reports mismatched values. How do you debug?**

**Answer:**

* Compare API output vs actuarial formula.
* Query DB for same values.
* Check if rounding rules applied differently.

**Example:**
Premium = \$499.99 expected, API returned \$500.
→ Found API applied rounding to nearest integer. Business aligned.

---

## **46. How do you validate error codes/messages in APIs?**

**Answer:**

* Verify correct status codes (4xx, 5xx).
* Validate user-friendly messages.
* Ensure no sensitive data exposed.

**Example:**
Claim API with invalid ID:

* Response = `404 Not Found "Claim ID does not exist"`.
  No internal stack trace exposed.

---

## **47. How do you test file upload/download APIs in BFSI systems?**

**Answer:**

* Test file type/size validation.
* Upload → DB entry created.
* Download → Verify content + integrity.

**Example:**
Upload KYC document (PDF, 2MB).

* Response = Success.
* DB entry created.
  Download → File matched SHA checksum.

---

## **48. You are validating reconciliation between API response and nightly batch jobs. How do you handle it?**

**Answer:**

* Run API during day → capture data.
* Compare vs nightly batch report.
* Validate totals match.

**Example:**
Fund Contribution API credited \$5000.
Batch job report → Showed \$5000 next morning.
→ Reconciliation successful.

---

## **49. A performance test shows 5% API failures under load. How do you analyze root cause?**

**Answer:**

* Analyze server logs (timeouts, DB locks).
* Check network latency.
* Validate test data contention.
* Work with infra/dev teams to fix.

**Example:**
Superannuation API 5% failed.

* Logs showed DB connection pool exhausted.
* Increased pool size → Retest → Failures reduced to 0%.

---

## **50. You are preparing an API test summary report for stakeholders. What do you include?**

**Answer:**

* Scope (APIs tested).
* Execution summary (pass/fail).
* Defect summary (open/closed, severity).
* Performance & security results.
* Risks & recommendations.

**Example:**
*Report for Claims APIs:*

* 50 APIs tested, 48 Passed, 2 Failed (Critical).
* Avg response time = 1.9s (<2s SLA).
* No open security issues.
* Recommendation: Release with 2 defects deferred.

---

Perfect 👍 Let’s dive into **Skill 5: Automation Testing (Selenium, Cucumber, SOAPUI, Frameworks)** with **Q1–Q50 covering Basic + Advanced**.
I’ll give **detailed descriptive answers + BFSI/Insurance project examples** for each.

---

# **Skill 5: Automation Testing – Q1–Q50 (Basic + Advanced)**

---

## **Basic Questions (Q1–Q25)**

---

### **1. What is Selenium, and why is it used in test automation?**

**Answer:**

* Selenium is an open-source tool for automating web browsers.
* Supports multiple languages (Java, Python, C#) and browsers (Chrome, Firefox, Edge).
* Used in BFSI apps to automate **policy creation, fund transfers, premium payments** workflows.

**Example:**
Automated **insurance login + policy issuance** → Reduced manual testing effort from 4 hrs to 30 mins.

---

### **2. What are the main components of Selenium?**

**Answer:**

* **Selenium WebDriver** → Automates browser.
* **Selenium Grid** → Runs tests in parallel across browsers/machines.
* **Selenium IDE** → Record & playback tool.

**Example:**
Used **Selenium Grid** to run policy renewal test cases across Chrome, Firefox → Cross-browser validation.

---

### **3. What is the difference between Selenium WebDriver and Selenium Grid?**

**Answer:**

* **WebDriver** → Executes scripts in a single browser instance.
* **Grid** → Distributes test execution across multiple environments → supports parallel testing.

**Example:**
Regression suite = 500 tests.

* WebDriver = 10 hrs sequential.
* Grid = 2 hrs parallel execution.

---

### **4. What are locators in Selenium?**

**Answer:**
Locators identify elements on a web page:

* ID, Name, ClassName, XPath, CSS Selector, LinkText, TagName.

**Example:**
Insurance login form:

```java
driver.findElement(By.id("username")).sendKeys("testuser");
```

---

### **5. What is XPath, and when do you use it?**

**Answer:**

* XPath = XML Path Language, used to locate elements.
* Supports absolute (`/html/body/div`) and relative (`//input[@id='username']`).
* Used when no unique ID/class available.

**Example:**
Locate **policy search box**:

```java
driver.findElement(By.xpath("//input[@placeholder='Enter Policy Number']")).sendKeys("POL123");
```

---

### **6. How do you handle dynamic elements in Selenium?**

**Answer:**

* Use **dynamic XPath/CSS**.
* Use `contains()`, `starts-with()`.
* Implement explicit waits.

**Example:**
Dynamic claim ID element:

```java
driver.findElement(By.xpath("//div[contains(text(),'Claim ID')]")).click();
```

---

### **7. What are waits in Selenium? Difference between implicit and explicit wait?**

**Answer:**

* **Implicit Wait:** Global, waits for element for fixed time.
* **Explicit Wait:** Waits for specific condition (element visible/clickable).

**Example:**

```java
WebDriverWait wait = new WebDriverWait(driver, 10);
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("policyNumber")));
```

---

### **8. What is TestNG, and why is it used in automation?**

**Answer:**

* Testing framework for Java → provides annotations, assertions, parallel execution, reporting.
* Used to structure automation test suites.

**Example:**
Insurance smoke pack implemented with `@Test` methods in TestNG, generated **HTML reports** for stakeholders.

---

### **9. What is the Page Object Model (POM)?**

**Answer:**

* Design pattern separating test logic from UI locators.
* Improves reusability & maintainability.

**Example:**
`LoginPage.java` → Contains locators for username, password, login button.
`LoginTest.java` → Calls methods from LoginPage.

---

### **10. How do you handle pop-ups in Selenium?**

**Answer:**

* Use `driver.switchTo().alert()` for alerts.
* Use window handles for multiple browser tabs.

**Example:**
Claim submission confirmation:

```java
Alert alert = driver.switchTo().alert();
alert.accept();
```

---

### **11. What are the advantages of Cucumber in test automation?**

**Answer:**

* Uses **Gherkin syntax** → readable by business users.
* Bridges gap between BAs, SMEs, and QA.
* Supports BDD (Behavior Driven Development).

**Example:**
UAT scenarios for **fund withdrawal** automated in Cucumber:

```gherkin
Scenario: Member withdraws funds
Given member is logged in
When member requests withdrawal of $5000
Then system deducts balance and shows confirmation
```

---

### **12. What is the difference between BDD and TDD?**

**Answer:**

* **TDD (Test Driven Development):** Developers write unit tests before code.
* **BDD (Behavior Driven Development):** Tests written in business-readable format before code.

**Example:**

* TDD → Dev writes JUnit test for `calculatePremium()`.
* BDD → QA writes Gherkin scenario for “Premium calculation rule.”

---

### **13. What is SOAPUI, and how is it used in BFSI projects?**

**Answer:**

* SOAPUI = API testing tool (SOAP + REST).
* Validates functional, security, performance of APIs.

**Example:**
Used SOAPUI to test **Loan Eligibility SOAP API** → validated age, income, credit score rules.

---

### **14. How do you validate API response using SOAPUI?**

**Answer:**

* Use XPath/XQuery assertions.
* Validate response fields, status, schema.

**Example:**
Insurance Claim SOAP response → Assert `//claimStatus = "Approved"`.

---

### **15. What is a hybrid automation framework?**

**Answer:**

* Combination of frameworks: Data-driven + Keyword-driven + Modular.
* Provides flexibility and scalability.

**Example:**
Superannuation project:

* Used Data-driven (Excel test data), Keyword-driven (business keywords), Modular design.

---

### **16. What is Continuous Testing in CI/CD pipelines?**

**Answer:**

* Running automated tests as part of build/deployment pipeline.
* Provides fast feedback, ensures quality before release.

**Example:**
In Jenkins → Triggered Selenium + SOAPUI tests post-build → Deployment blocked if >2 critical tests failed.

---

### **17. How do you integrate Selenium tests into Jenkins?**

**Answer:**

* Store code in Git.
* Configure Jenkins job to run `mvn test`.
* Publish TestNG/Allure reports.

**Example:**
Claims regression suite automated → Jenkins nightly build → TestNG HTML report emailed to QA + PM.

---

### **18. What is Data-Driven Testing in Selenium?**

**Answer:**

* Test logic remains same, data varies.
* Data stored in Excel, CSV, DB, JSON.

**Example:**
Test **policy creation** with multiple customers → Driven by Excel file (Name, Age, Premium).

---

### **19. How do you capture screenshots in Selenium for failed tests?**

**Answer:**

* Use `TakesScreenshot` interface.
* Integrate with reporting tools.

**Example:**
On failure → Captured screenshot of **premium error page** → Attached in Jenkins report.

---

### **20. What is the difference between Functional Automation and API Automation?**

**Answer:**

* **Functional Automation (Selenium):** UI-based validation.
* **API Automation (SOAPUI, RestAssured):** Backend service testing.

**Example:**

* UI Automation: Enter DOB → Verify premium on screen.
* API Automation: Call `/premiumCalculator` → Verify JSON response.

---

### **21. How do you parameterize tests in Cucumber?**

**Answer:**

* Use placeholders in Gherkin steps → Pass data via Examples/DataTables.

**Example:**

```gherkin
Scenario Outline: Premium calculation
Given member age <age>
When policy sum assured is <sum>
Then premium should be <premium>
Examples:
| age | sum   | premium |
| 30  | 10000 | 200     |
| 60  | 10000 | 400     |
```

---

### **22. What are common challenges in Selenium automation?**

**Answer:**

* Dynamic elements.
* Synchronization issues.
* Test data management.
* Maintenance overhead.

**Example:**
Insurance portal → Claim IDs generated dynamically → Needed dynamic XPath + waits.

---

### **23. How do you validate PDF reports in automation?**

**Answer:**

* Use Apache PDFBox/iText libraries.
* Extract text, compare with expected.

**Example:**
Download **policy statement PDF** → Validate name, premium, policy number.

---

### **24. How do you integrate API + UI automation in one framework?**

**Answer:**

* Use hybrid framework with RestAssured (API) + Selenium (UI).
* Test workflow end-to-end.

**Example:**
Created policy via API → Verified in UI (Selenium).

---

### **25. What is parallel execution in Selenium? How do you achieve it?**

**Answer:**

* Running tests simultaneously across browsers/machines.
* Achieved with Selenium Grid, TestNG parallel threads, Docker Selenium.

**Example:**
Policy regression suite executed on Chrome + Firefox in parallel → 60% time reduction.

---

## **Advanced Questions (Q26–Q50)**

---

### **26. How do you design a scalable automation framework for BFSI projects?**

**Answer:**

* Use POM + Hybrid framework.
* Separate test data, locators, utilities.
* Implement logging, reporting, CI/CD integration.

**Example:**
Superannuation framework included:

* Selenium + TestNG + Extent Reports.
* DB utility for validating contribution data.

---

### **27. How do you maintain automation scripts when UI changes frequently?**

**Answer:**

* Use **POM + central object repository**.
* Implement resilient locators (XPath functions).
* Run nightly builds to catch failures early.

**Example:**
Claims module UI redesigned → Only LoginPage class updated → All tests continued working.

---

### **28. How do you handle CAPTCHAs in automation?**

**Answer:**

* Bypass in lower environments.
* Use mock/stub APIs.
* If mandatory, use manual intervention.

**Example:**
Insurance login CAPTCHA bypassed via config in SIT/UAT.

---

### **29. How do you integrate automation with test management tools (ALM/JIRA)?**

**Answer:**

* Use plugins/connectors (Zephyr, Xray, ALM-QC).
* Push execution results from automation into tool.

**Example:**
Cucumber + JIRA Xray → Automated execution results mapped to UAT stories.

---

### **30. How do you validate API responses in automation using RestAssured?**

**Answer:**

* Send requests → Validate status codes, headers, body.
* Use JSONPath assertions.

**Example:**

```java
given().get("/policy/12345")
.then().statusCode(200)
.body("premium", equalTo(500));
```

---

### **31. How do you implement reusability in automation frameworks?**

**Answer:**

* Create **utility classes** (DB, API, File).
* Centralize locators in POM.
* Parameterize test data.

**Example:**
DB Utility → Used across multiple tests to validate premium, policy data.

---

### **32. How do you validate database in automation tests?**

**Answer:**

* Use JDBC in Java.
* Query DB and compare with UI/API response.

**Example:**
Policy UI shows premium = \$500.
DB Query → premium = \$500.
Automation validated match.

---

### **33. How do you handle test data dependencies in automation?**

**Answer:**

* Use APIs to create preconditions.
* Implement data factory scripts.
* Use unique IDs for each run.

**Example:**
Created new customer via API before Selenium executed policy creation.

---

### **34. How do you validate XML responses in SOAPUI automation?**

**Answer:**

* Use XPath/XQuery assertions.
* Compare against XSD schema.

**Example:**
SOAP Response → `<claimStatus>Approved</claimStatus>`
Automation validated against schema.

---

### **35. How do you manage reporting in automation?**

**Answer:**

* Use TestNG/Extent/Allure reports.
* Include logs, screenshots, execution stats.

**Example:**
Extent Reports showed **failed claim tests** + screenshots + DB values.

---

### **36. How do you ensure automation coverage aligns with business priorities?**

**Answer:**

* Use **Risk-based test selection**.
* Align automation to high-value business processes.

**Example:**
Automated **premium calculation + claim workflows** (critical).
Deferred UI cosmetic automation.

---

### **37. How do you handle flaky tests in automation?**

**Answer:**

* Stabilize waits.
* Retry mechanism.
* Isolate environment/data issues.

**Example:**
Fund transfer test failed intermittently → Added explicit wait for confirmation message → Stabilized.

---

### **38. How do you integrate automation with DevOps CI/CD pipelines?**

**Answer:**

* Integrate with Jenkins/Azure DevOps.
* Run automation after build.
* Publish results automatically.

**Example:**
Jenkins pipeline triggered Cucumber regression nightly → Results emailed to stakeholders.

---

### **39. How do you automate API + DB validations together?**

**Answer:**

* Call API → Extract response.
* Query DB → Compare with API response.

**Example:**
Withdrawal API returned balance \$15,000.
DB Query → \$15,000.
Automation validated match.

---

### **40. How do you achieve cross-browser automation in Selenium?**

**Answer:**

* Use WebDriverManager/Grid.
* Parameterize browser in config.

**Example:**
Executed **insurance portal regression** on Chrome + Firefox + Edge.

---

### **41. How do you test file uploads in automation?**

**Answer:**

* Use `sendKeys(filePath)` for `<input type=file>`.
* Validate DB/file system entry.

**Example:**
Uploaded **KYC PDF** → Verified file entry stored in DB.

---

### **42. How do you design data-driven tests in SOAPUI?**

**Answer:**

* Use DataSource step (Excel/CSV/DB).
* Parameterize request values.

**Example:**
Tested Loan API with 100 customers from Excel file.

---

### **43. How do you achieve CI integration for SOAPUI tests?**

**Answer:**

* Run tests with testrunner.sh/.bat.
* Integrate with Jenkins/Azure pipelines.

**Example:**
SOAPUI loan API regression executed nightly in Jenkins job.

---

### **44. How do you handle authorization tokens in automation?**

**Answer:**

* Fetch token via API.
* Store in environment variable.
* Use in subsequent requests.

**Example:**
OAuth token generated → Used in Wealth APIs for portfolio retrieval.

---

### **45. How do you validate response time SLA in automation?**

**Answer:**

* Capture response time.
* Assert against SLA.

**Example:**
API SLA = <2 sec.
Automation asserted response = 1.8s → Passed.

---

### **46. How do you implement CI/CD smoke pack automation?**

**Answer:**

* Create minimal critical test pack.
* Run on every build.

**Example:**
Smoke pack: Login, Policy Search, Claim Submission.
Executed in Jenkins every build.

---

### **47. How do you automate workflows across APIs and UI?**

**Answer:**

* Hybrid framework combining Selenium + RestAssured.
* Use API for setup, UI for validation.

**Example:**
Created policy via API → Verified in UI → Downloaded statement.

---

### **48. How do you measure automation ROI in projects?**

**Answer:**

* Compare manual effort saved vs automation effort.
* Calculate cost/time reduction.

**Example:**
Policy regression manual = 5 days.
Automation = 2 hrs.
ROI = (5 days – 2 hrs) / automation effort.

---

### **49. How do you handle versioning of test automation scripts?**

**Answer:**

* Store in Git.
* Branch per release.
* Merge after validation.

**Example:**
Claims automation branched into Release\_1.0, Release\_2.0.

---

### **50. What’s your strategy to scale automation in enterprise BFSI systems?**

**Answer:**

* Prioritize business-critical workflows.
* Use hybrid framework (UI + API + DB).
* Build modular, reusable libraries.
* Integrate with DevOps pipelines.

**Example:**
Scaled automation to cover **policy, claims, contributions** in insurance → Achieved 70% regression automation in 6 months.

---

Perfect 👍 Let’s move to **Skill 6: Tools & Environment (ALM, JIRA, ERP/CRM, PEGA, Test Data, Test Environments)** and expand **Q1–Q50 (Basic + Advanced + Scenario-based)** with BFSI/Insurance/Superannuation project examples.

---

# **Skill 6: Tools & Environment – ALM, JIRA, Test Data, ERP/CRM/PEGA, Test Environments**

---

## **Basic Questions (Q1–Q15)**

---

### **1. What is ALM (Application Lifecycle Management), and why is it used in testing?**

**Answer:**

* ALM = Tool for managing **requirements → test cases → execution → defects → reports**.
* Ensures **traceability** across lifecycle.

**Example:**
Mapped Insurance requirement *“Policy Renewal”* → Test cases in ALM → Linked to executed runs → Defects logged.

---

### **2. What is JIRA, and how is it used in test management?**

**Answer:**

* JIRA = Issue/Project tracking tool.
* Extended with plugins (Xray, Zephyr) for test management.

**Example:**

* UAT test cases stored in **Xray (JIRA)**.
* Defects raised against user stories → Linked to sprint backlog.

---

### **3. What is the difference between ALM and JIRA?**

**Answer:**

* **ALM:** Traditional, used in regulated BFSI projects, strong in requirements traceability.
* **JIRA:** Agile-focused, flexible, widely used in modern DevOps projects.

**Example:**

* Insurance core system (legacy) → ALM.
* Digital insurance portal → JIRA + Xray.

---

### **4. How do you manage test cases in ALM?**

**Answer:**

* Create test cases in Test Plan module.
* Link to requirements.
* Execute in Test Lab.
* Log defects in Defects module.

**Example:**
Superannuation withdrawal TC executed in Test Lab → Failed → Defect auto-logged.

---

### **5. What are dashboards and reports in JIRA/ALM?**

**Answer:**

* Visual summaries of execution, defect metrics, coverage.
* Used by QA leads/PMs for daily reporting.

**Example:**
Insurance SIT Dashboard → 80% executed, 60% pass rate, 15 open critical defects.

---

### **6. How do you link requirements → test cases → defects in ALM/JIRA?**

**Answer:**

* Use RTM (Requirement Traceability Matrix).
* ALM: Built-in traceability feature.
* JIRA: Use Xray/Zephyr to link stories → tests → defects.

**Example:**
Requirement *“AML Alert for >\$10K transactions”* → Linked test → Defect logged when failed.

---

### **7. What is ERP testing, and why is it important?**

**Answer:**

* ERP (SAP/Oracle) testing validates finance, HR, supply chain modules.
* Important because ERP is backbone of BFSI operations.

**Example:**
SAP Payroll module → Validated salary deductions, PF contributions, tax calculations.

---

### **8. What is CRM testing, and how does it relate to insurance/BFSI?**

**Answer:**

* CRM manages customer data, onboarding, servicing.
* In BFSI, CRM integrates with core insurance/banking.

**Example:**
Created new customer in CRM → Validated sync in Policy Admin system.

---

### **9. What is PEGA, and how do you test it?**

**Answer:**

* PEGA = Low-code BPM tool for workflows (claims, onboarding).
* Testing involves UI, business rules, workflows.

**Example:**
PEGA Claims app → Submitted claim, validated SLA workflow executed correctly.

---

### **10. What is the role of test data management (TDM)?**

**Answer:**

* Ensures right test data is available, secure, masked.
* Critical in BFSI → Sensitive data.

**Example:**
Masked PII in DB → Created synthetic policyholder data for SIT.

---

### **11. How do you handle PII data in BFSI testing?**

**Answer:**

* Use **data masking** (replace with fictitious values).
* Follow GDPR/PCI standards.

**Example:**
Customer SSN replaced with `XXX-XX-1234` in SIT environment.

---

### **12. What are test environments in BFSI projects?**

**Answer:**

* Types: Dev, SIT, UAT, Pre-prod, Perf.
* Each serves a different testing phase.

**Example:**

* SIT → System integration validation.
* UAT → SME sign-off.
* Perf → Load testing fund transactions.

---

### **13. What is environment virtualization, and why is it used?**

**Answer:**

* Virtualizing APIs/systems not always available.
* Ensures SIT continues without dependency.

**Example:**
Payment API not ready → Created stub returning `{ "status":"Approved" }`.

---

### **14. What is the role of service virtualization in BFSI testing?**

**Answer:**

* Simulates unavailable third-party services (payment, credit bureau).
* Reduces dependency delays.

**Example:**
Simulated **Credit Bureau API** during loan testing.

---

### **15. What challenges do you face with test environments?**

**Answer:**

* Unstable builds.
* Data not refreshed.
* Conflicts with parallel projects.

**Example:**
Superannuation SIT env crashed → 40% tests blocked → Escalated in defect triage.

---

## **Advanced Questions (Q16–Q30)**

---

### **16. How do you plan test data for large-scale BFSI projects?**

**Answer:**

* Identify required data sets (policies, claims, members).
* Create synthetic + subset of masked prod data.
* Maintain version-controlled datasets.

**Example:**
Needed 10,000 customers with different ages, policy types → Generated synthetic data.

---

### **17. How do you refresh test environments without impacting ongoing testing?**

**Answer:**

* Schedule refresh windows.
* Backup data.
* Communicate with teams.

**Example:**
DB refresh scheduled Sat 2 AM → QA validated data post-refresh before execution resumed.

---

### **18. How do you manage multiple environments (SIT, UAT, Perf)?**

**Answer:**

* Maintain config files per env.
* Use CI/CD pipeline variables.
* Automate deployments.

**Example:**
Policy API executed in SIT (`sit.api.com`) vs UAT (`uat.api.com`).

---

### **19. How do you monitor environment health?**

**Answer:**

* Automated health-check scripts.
* Monitor DB uptime, API availability.
* Daily sanity runs.

**Example:**
Health-check: Ping core insurance API, DB connection test.

---

### **20. How do you integrate test automation with JIRA?**

**Answer:**

* Use plugins (Xray/Zephyr).
* Push execution results into JIRA via API.

**Example:**
Cucumber automation → Pushed results into JIRA Xray nightly.

---

### **21. How do you prioritize test data for SIT vs UAT?**

**Answer:**

* SIT: Wide range of technical scenarios.
* UAT: Business-realistic data.

**Example:**

* SIT: Policy with invalid DOB.
* UAT: Policy with real customer profile.

---

### **22. How do you ensure test data compliance with GDPR/PCI?**

**Answer:**

* Use **data masking tools**.
* Restrict PII in lower environments.

**Example:**
Masked Credit Card in SIT → `4111-XXXX-XXXX-1234`.

---

### **23. How do you manage concurrent testing in shared environments?**

**Answer:**

* Use environment booking systems.
* Coordinate execution schedules.
* Use separate datasets per team.

**Example:**
Claims team booked SIT-1, Policy team used SIT-2.

---

### **24. How do you handle ERP (SAP/Oracle) integration testing?**

**Answer:**

* Validate data flow from ERP to BFSI apps.
* Use DB queries + reconciliation reports.

**Example:**
Payroll deduction in SAP → Validated contribution entry in Superannuation system.

---

### **25. How do you validate CRM integration in insurance projects?**

**Answer:**

* Create customer in CRM.
* Check sync in Core Insurance DB.
* Verify updates propagate both ways.

**Example:**
CRM → Created “John Doe.”
Insurance system → Auto-created customer profile.

---

### **26. How do you test PEGA workflows?**

**Answer:**

* Validate case lifecycle states.
* Test SLAs and escalations.
* Automate with Selenium/PEGA APIs.

**Example:**
Claim case in PEGA → Submitted → SLA triggered → Escalation email sent.

---

### **27. How do you manage defect triage in JIRA/ALM?**

**Answer:**

* Daily defect meetings.
* Prioritize by severity & business impact.
* Assign owners.

**Example:**
Critical defect *“Premium miscalculated”* escalated → Hotfix applied.

---

### **28. How do you integrate ALM/JIRA with CI/CD pipelines?**

**Answer:**

* Use APIs/plugins to push test results into ALM/JIRA.
* Enable dashboards auto-update.

**Example:**
Azure DevOps pipeline → Executed Selenium tests → Results updated in JIRA Zephyr.

---

### **29. How do you manage environment conflicts between parallel projects?**

**Answer:**

* Use **environment allocation matrix**.
* Communicate conflicts in PMO calls.

**Example:**
Insurance SIT env locked for Release 1 → Release 2 scheduled in SIT-2.

---

### **30. How do you manage configuration of test environments?**

**Answer:**

* Store configs in Git.
* Parameterize URLs, DB creds.
* Secure secrets with Vault/Azure Key Vault.

**Example:**
Switch API base URL by environment → Config-driven, no code changes.

---

## **Scenario-based Questions (Q31–Q50)**

---

### **31. During SIT, environment crashes daily. How do you report and manage it?**

**Answer:**

* Track failures separately as environment defects.
* Report % test cases blocked.
* Escalate to infra.

**Example:**
Day 1: 200 planned, 80 blocked → Reported in Daily QA Summary.

---

### **32. UAT SMEs complain test data doesn’t reflect real customers. What do you do?**

**Answer:**

* Collaborate with business to load realistic test data.
* Mask prod data.
* Create synthetic near-real profiles.

**Example:**
Loaded real-like “retiree profiles” into UAT for pension testing.

---

### **33. ERP migration test reveals mismatched balances. How do you validate?**

**Answer:**

* Compare DB balances pre/post migration.
* Reconcile totals with reports.

**Example:**
Balance before migration = \$1M. After = \$999,500.
→ Found rounding error in SAP integration.

---

### **34. SIT execution blocked due to missing third-party API. How do you proceed?**

**Answer:**

* Use service virtualization.
* Mock expected responses.
* Document risk.

**Example:**
Credit Bureau API unavailable → Stub returned `creditScore=750`.

---

### **35. Multiple teams need same SIT environment. How do you coordinate?**

**Answer:**

* Allocate time slots.
* Split environments if possible.
* Use dataset isolation.

**Example:**
Claims team used SIT-1 (AM), Policy team SIT-1 (PM).

---

### **36. A defect in CRM is due to data mismatch with Insurance system. How do you handle RCA?**

**Answer:**

* Compare sync logs.
* Trace API mapping.
* Validate DB entries.

**Example:**
CRM → Customer DOB = 1990.
Insurance → 1980.
→ Mapping error in middleware → Fix applied.

---

### **37. Your test environment doesn’t have enough capacity for load testing. How do you proceed?**

**Answer:**

* Use scaled cloud environments.
* Run smaller loads, extrapolate.
* Coordinate with infra team.

**Example:**
Ran load test for 500 users in SIT → Extrapolated results for 2000 users in prod-like cloud env.

---

### **38. UAT team raises duplicate defects in JIRA. How do you manage?**

**Answer:**

* Use search & filters to avoid duplicates.
* Merge duplicates.
* Communicate defect IDs clearly.

**Example:**
Defects “DOB validation failed” raised twice → Merged into DEF-101.

---

### **39. During SIT, DB refresh wipes test data. How do you recover?**

**Answer:**

* Maintain daily backups.
* Use automation scripts to reload data.
* Re-run impacted tests.

**Example:**
Reloaded 1000 policy records via SQL script in 1 hr.

---

### **40. Test cases fail in SIT but pass in UAT. What’s your approach?**

**Answer:**

* Compare environment configs.
* Check DB schema differences.
* Align builds.

**Example:**
Premium API returning wrong tax in SIT → Config mismatch → Fixed.

---

### **41. A PEGA workflow case is stuck in “Under Review.” How do you debug?**

**Answer:**

* Check SLA settings.
* Review PEGA logs.
* Validate rules engine.

**Example:**
Escalation SLA missing in config → Case not moving → Fixed.

---

### **42. Stakeholders ask for real-time defect status across SIT/UAT. What tool/process do you use?**

**Answer:**

* Use JIRA dashboards.
* Share live ALM reports.

**Example:**
Dashboard → 120 defects open (10 critical) → Shared with PM daily.

---

### **43. Multiple SIT environments show inconsistent results. How do you ensure consistency?**

**Answer:**

* Align builds & configs.
* Validate DB refreshes are same.

**Example:**
SIT-1 tax rule 10%, SIT-2 tax rule 12% → Config mismatch → Corrected.

---

### **44. How do you manage versioning of test cases in ALM/JIRA across multiple releases?**

**Answer:**

* Use folders/branches for releases.
* Tag test cases with release version.

**Example:**
Policy Renewal → v1.0 test vs v2.0 test stored separately.

---

### **45. A defect is raised by UAT SME but not reproducible in SIT. How do you proceed?**

**Answer:**

* Compare environments.
* Review logs.
* Align configs.

**Example:**
Claim approval failing in UAT → Found missing hotfix in UAT build.

---

### **46. How do you validate data masking is applied correctly in SIT?**

**Answer:**

* Run DB queries.
* Validate PII masked.
* Check reports show masked values.

**Example:**
SSN displayed as `XXX-XX-1234` → Passed.

---

### **47. Test execution blocked by network/firewall issues. How do you handle?**

**Answer:**

* Raise infra ticket.
* Log blocked test cases.
* Escalate via PM.

**Example:**
Payments API unreachable → 30 tests blocked.

---

### **48. Multiple teams raise environment defects. How do you prioritize fixes?**

**Answer:**

* Classify by impact (Critical → SIT blocked).
* Escalate high priority.

**Example:**
DB outage = Critical.
Email service down = Medium.

---

### **49. Stakeholders ask for weekly environment usage report. How do you provide it?**

**Answer:**

* Track environment usage in JIRA/Excel.
* Generate weekly summary.

**Example:**
Report: SIT-1 used 60 hrs, SIT-2 used 40 hrs → Shared with PM.

---

### **50. How do you ensure environment readiness before starting SIT?**

**Answer:**

* Run environment health-check checklist.
* Verify DB loaded, APIs responsive.
* Execute smoke pack.

**Example:**
Executed 20 smoke cases → Login, Policy Create, Payment → All passed → SIT started.

---



---

# **Skill 7: Leadership & Collaboration – Q1–Q50**

---

## **Basic Questions (Q1–Q15)**

---

### **1. What is the role of a Senior Test Analyst in a project team?**

**Answer:**

* Act as **bridge between business SMEs, developers, and testers**.
* Define test approach, execute critical scenarios, review test cases.
* Mentor juniors, handle defect triage, report progress.

**Example:**
In an **insurance policy admin project**, Senior Test Analyst coordinated between UAT SMEs and offshore testers to ensure **premium calculation rules** were validated.

---

### **2. How does a Senior Test Analyst differ from a Test Analyst or Test Lead?**

**Answer:**

* **Test Analyst:** Focuses mainly on execution.
* **Senior Test Analyst:** Adds leadership, mentoring, domain expertise.
* **Test Lead:** Focuses on planning, reporting, resourcing.

**Example:**
In a **BFSI migration**, Test Analyst executed cases, Senior Test Analyst led **traceability reviews**, Test Lead managed **reporting to PMO**.

---

### **3. What are the key leadership qualities needed for a Senior Test Analyst?**

**Answer:**

* Strong **communication**, **decision-making**, **mentoring ability**, **domain expertise**, **conflict resolution**.

**Example:**
When a **premium mismatch defect** was disputed by developers, the Senior Test Analyst used actuarial formula knowledge to demonstrate it was valid → Defect accepted.

---

### **4. How do you ensure effective communication between testers, developers, and business SMEs?**

**Answer:**

* Use **daily stand-ups, defect triage, and clear documentation**.
* Translate technical details into business terms for SMEs.

**Example:**
Instead of saying “API returns 500 error,” communicated to SME: “System failed to calculate premium for members above 60 years.”

---

### **5. What is a defect triage meeting, and how do you conduct it?**

**Answer:**

* A structured session to review, prioritize, and assign defects.
* Includes testers, developers, BA, and PM.

**Example:**
In **SIT of claims module**, defects categorized: 10 critical (SIT blocking), 20 medium → Only critical prioritized for hotfix.

---

### **6. Why is stakeholder management important in test delivery?**

**Answer:**

* Ensures alignment of expectations.
* Builds trust and avoids surprises at UAT/production.

**Example:**
In a **superannuation fund project**, early engagement with business saved effort by clarifying **withdrawal rules** before testing started.

---

### **7. How do you manage expectations with business users during UAT?**

**Answer:**

* Provide **daily status updates**.
* Set clear entry/exit criteria.
* Align defect resolution SLAs.

**Example:**
SMEs expected all cosmetic defects fixed → Clarified only **high severity business defects** fixed before go-live.

---

### **8. What is the role of a mentor in a testing team?**

**Answer:**

* Guide juniors in domain, tools, and best practices.
* Provide constructive feedback.
* Pair for knowledge transfer.

**Example:**
Mentored 2 junior testers in **JIRA + Selenium basics** → Within 2 months, they independently handled UAT support.

---

### **9. How do you handle conflicts between testers and developers?**

**Answer:**

* Focus on **facts, not blame**.
* Use requirements/RTM as reference.
* Escalate only if unresolved.

**Example:**
Developer rejected defect as “not reproducible.” Senior Test Analyst demonstrated with logs + screenshots → Defect reopened and fixed.

---

### **10. How do you ensure test results are clearly communicated to non-technical stakeholders?**

**Answer:**

* Use **dashboards, defect trends, business impact language**.
* Avoid technical jargon.

**Example:**
Instead of “20% test cases failed due to DB errors,” reported: “4 out of 5 critical claim workflows are blocked.”

---

### **11. What soft skills are essential for a Senior Test Analyst?**

**Answer:**

* Communication.
* Leadership.
* Time management.
* Negotiation.
* Adaptability.

---

### **12. How do you build trust and credibility with stakeholders?**

**Answer:**

* Be transparent about risks.
* Deliver commitments consistently.
* Provide data-driven reporting.

**Example:**
Shared **defect leakage analysis** openly → Stakeholders trusted QA more.

---

### **13. What’s the difference between reporting progress and reporting risks?**

**Answer:**

* **Progress:** Completed execution, pass/fail status.
* **Risks:** Future threats (environment instability, delays, dependencies).

**Example:**
Progress: “80% executed.”
Risk: “If environment downtime continues, SIT may slip by 5 days.”

---

### **14. How do you ensure collaboration in Agile teams?**

**Answer:**

* Participate in daily stand-ups, sprint planning, retrospectives.
* Pair with developers for early defect detection.

**Example:**
Worked with Devs in sprint to validate **premium calculation API** before UI was ready.

---

### **15. Why is continuous feedback important in test leadership?**

**Answer:**

* Improves tester performance.
* Prevents repeat mistakes.
* Encourages team growth.

**Example:**
After UAT, shared feedback with juniors: Good defect reporting but needed clearer reproduction steps.

---

## **Advanced Questions (Q16–Q30)**

---

### **16. How do you prioritize test execution when deadlines are tight?**

**Answer:**

* Focus on **risk-based testing**.
* Cover critical business flows first.

**Example:**
In **loan origination project**, executed “loan approval workflow” before cosmetic UI tests.

---

### **17. How do you ensure traceability across distributed teams?**

**Answer:**

* Use ALM/JIRA + RTM.
* Review weekly with offshore teams.

**Example:**
Requirement “AML Alerts” → Linked test cases in JIRA → Verified by onshore QA lead.

---

### **18. How do you handle defect leakage into production?**

**Answer:**

* Conduct RCA.
* Strengthen test coverage in SIT.
* Add preventive regression tests.

**Example:**
Defect missed: “Tax not applied for international customers.” → Added scenario in regression pack.

---

### **19. How do you influence stakeholders without authority?**

**Answer:**

* Use **data + risk-based arguments**.
* Build credibility via consistent reporting.

**Example:**
Business resisted extending SIT. Showed data → “40% of claims workflows untested.” → Extension approved.

---

### **20. How do you provide constructive feedback to juniors?**

**Answer:**

* Highlight positives first.
* Suggest improvement areas with examples.
* Mentor via pairing.

**Example:**
Junior missed negative test cases → Conducted workshop on “negative scenarios in BFSI systems.”

---

### **21. How do you balance test quality vs delivery timelines?**

**Answer:**

* Prioritize critical flows.
* Defer low-risk tests.
* Negotiate scope with PM.

**Example:**
Skipped minor UI tests, focused on **premium + claims APIs** before go-live.

---

### **22. How do you motivate testers during tight deadlines?**

**Answer:**

* Appreciate effort.
* Rotate repetitive tasks.
* Provide visibility of their impact.

**Example:**
Shared with testers: “Your defect detection saved \$50K by preventing claim miscalculation.”

---

### **23. How do you handle cultural/geographical differences in global teams?**

**Answer:**

* Schedule overlap meetings.
* Respect communication styles.
* Document discussions.

**Example:**
India QA + US SMEs → Daily overlap at 7 PM IST.

---

### **24. How do you manage last-minute requirement changes?**

**Answer:**

* Reassess impact.
* Re-prioritize tests.
* Communicate risks.

**Example:**
Tax rules changed 2 days before UAT → Re-executed only impacted test cases.

---

### **25. How do you escalate risks to management?**

**Answer:**

* Provide data (defect counts, execution status).
* Suggest mitigation.

**Example:**
Reported: “40% SIT blocked due to API downtime → Request infra escalation.”

---

### **26. How do you negotiate with PM on test timelines?**

**Answer:**

* Show scope, effort estimates.
* Suggest risk-based cut-down.

**Example:**
Negotiated → Reduced test pack from 2000 to 1200 by focusing on critical flows.

---

### **27. How do you resolve defect severity/priority conflicts?**

**Answer:**

* Use business impact as baseline.
* Facilitate discussion with BA.

**Example:**
Dev marked as low → “Button misaligned.” SME insisted high → Aligned to medium after discussion.

---

### **28. How do you present test metrics to executives?**

**Answer:**

* Use KPIs: Execution %, Defects by severity, Defect density.
* Keep it visual.

**Example:**
Weekly dashboard → 80% executed, 10 critical defects, 95% traceability.

---

### **29. How do you ensure juniors learn BFSI domain knowledge?**

**Answer:**

* Domain workshops.
* Share real-world examples.
* Pair juniors with SMEs.

**Example:**
Conducted session on **Life Insurance Premium Rules** → Juniors designed better test cases.

---

### **30. How do you drive continuous improvement in a QA team?**

**Answer:**

* Retrospective reviews.
* Automate repetitive tests.
* Share best practices.

**Example:**
Introduced “defect RCA workshop” → Reduced defect leakage by 20%.

---

## **Scenario-based Questions (Q31–Q50)**

---

### **31. Developer rejects your defect as “Not a bug,” but SME insists it is critical. How do you resolve?**

**Answer:**

* Collect evidence (screenshots, logs, DB).
* Refer to requirement/RTM.
* Escalate to BA/PO if conflict remains.

---

### **32. Business users log defects via emails during UAT. How do you enforce proper process?**

**Answer:**

* Request SMEs to log in JIRA/ALM.
* Provide quick training.
* QA logs email defects temporarily.

---

### **33. SIT is delayed due to environment downtime. How do you report it?**

**Answer:**

* Document blocked % cases.
* Raise environment defects.
* Escalate impact to PM.

---

### **34. Junior tester repeatedly makes mistakes in test design. How do you mentor them?**

**Answer:**

* Review their cases.
* Pair them for execution.
* Provide domain + design training.

---

### **35. SMEs request daily test progress reports. What do you include?**

**Answer:**

* Execution %, Pass/Fail count, Defects open/closed.
* Risks & blockers.

---

### **36. SIT nearing completion, 10 critical defects open. Business push for UAT. What do you recommend?**

**Answer:**

* Share defect impact.
* Negotiate deferred fixes.
* Suggest partial UAT only.

---

### **37. Conflict arises between devs & testers on defect root cause. How do you mediate?**

**Answer:**

* Review logs, DB.
* Use neutral RCA session.
* Document final decision.

---

### **38. You are asked to present test outcomes to senior executives. What do you highlight?**

**Answer:**

* Business impact.
* Execution coverage.
* Defect trends.
* Go-live risks.

---

### **39. Agile team frequently changes requirements. How do you ensure alignment?**

**Answer:**

* Participate in sprint grooming.
* Update test cases quickly.
* Run exploratory testing.

---

### **40. Vendor APIs fail often during SIT. How do you manage?**

**Answer:**

* Use stubs.
* Document risks.
* Retest when vendor fixes.

---

### **41. UAT SMEs not available on time. How do you handle?**

**Answer:**

* Escalate to PM.
* Adjust execution timeline.
* Prioritize tests SMEs can review quickly.

---

### **42. Regulatory project with strict deadlines. How do you ensure timely test delivery?**

**Answer:**

* Risk-based testing.
* Parallel execution.
* Daily reporting.

---

### **43. You need to mentor juniors on insurance domain. How do you plan?**

**Answer:**

* Prepare short domain modules.
* Provide hands-on practice.
* Conduct quizzes.

---

### **44. Manager asks for test process improvements. What do you suggest?**

**Answer:**

* Introduce automation for regression.
* Improve defect RCA process.
* Standardize templates.

---

### **45. Testers execute cases but don’t log defects properly. How do you fix?**

**Answer:**

* Conduct defect logging workshop.
* Provide templates.
* Review defects daily.

---

### **46. You need to run defect triage meeting with multiple stakeholders. How do you prepare?**

**Answer:**

* Collect defect stats.
* Categorize by severity.
* Assign priorities.

---

### **47. Team overloaded with regression. How do you manage?**

**Answer:**

* Automate high-frequency tests.
* Divide regression pack.
* Negotiate scope with PM.

---

### **48. Business asks for test closure report. What do you include?**

**Answer:**

* Scope covered.
* Execution summary.
* Defect summary.
* Risks & lessons learned.

---

### **49. UAT defects were not caught in SIT. How do you address?**

**Answer:**

* Conduct RCA.
* Add missed scenarios into SIT regression.
* Share improvements with team.

---

### **50. Asked to create mentorship plan for juniors. How do you design it?**

**Answer:**

* Define skill gaps.
* Assign mentors.
* Provide shadowing + feedback.
* Track progress.

---

