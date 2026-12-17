# Shift Left with IBM Bob: Design, Test and Fix a Booking Ownership Gap in Galaxium Travels

## Introduction

Security issues are cheaper to fix the earlier they are found. Shift-left security means moving security work earlier in the development lifecycle, into requirements, design and tests, instead of discovering problems after deployment. IBM Bob can help us understand existing code, evaluate implementation approaches, turn security requirements into tests, implement a focused fix and validate the result.

In this tutorial, we use IBM Bob with the Galaxium Travels application to fix a missing ownership check in the booking cancellation flow. Before the fix, POST /cancel/{booking_id} let any caller cancel any booking if they knew its id. Instead of editing code straight away, we explore and design in read-only modes, write failing security tests first, approve a focused change and validate the results.

Throughout the tutorial we capture the prompts we used, the analysis Bob provided, the changes we approved and the results we reviewed. AI responses vary with context, prompts and environment, so the output you receive may differ from what is shown here.

## Where this tutorial fits?

This tutorial is the middle step of a three-part security series for Galaxium Travels. Each tutorial covers a different stage, and you can follow them in order or on their own:

- Audit code: identify security gaps in the existing code. This is where the ownership gap in booking cancellation can first be found, as one of the access-control findings.

- Shift left (this tutorial): analyse, test and fix one existing gap with human approval, starting from the tests.

- Generate secure code: prevent similar gaps when creating new code, so the same class of issue is not reintroduced.

Related tutorials: [Audit code and generate reports](https://bob.ibm.com/docs/ide/tutorials/audit-code)

[Generate secure code with an actor-critic workflow](https://bob.ibm.com/docs/ide/tutorials/generate-secure-code)

## Why shift left?

The later a flaw is found, the more it costs. A gap caught in design is a conversation, a gap caught in a test is a quick fix, and a gap caught in production can be an incident with data exposure, emergency patches and rework across several components. This tutorial moves each stage of the fix as far left as possible:

- Requirements and design (Steps 1 and 2): we explore the code and evaluate options in read-only Ask mode and Plan mode, so Bob cannot change application code until we approve. The restriction is enforced by the mode, not only by how we word the prompt.
- Tests and code (Steps 3 and 4): we turn the security requirement into failing tests before any production code is written, then approve a focused implementation. The change is complete only when those tests pass.
- Verification (Steps 5 and 6): we review the automated test results and validate the running REST endpoint. We check that requests without a valid identity are rejected, cross-user cancellation is denied, owners can cancel, and failed attempts change nothing.

Throughout, we stay responsible for the decisions: we review Bob's recommendations, approve changes deliberately and verify the results instead of relying on Bob's summary.

## What will we build?

A booking cancellation flow that identifies the caller from an X-User-Id header and allows only the booking's owner to cancel. The flow returns four distinct error outcomes (401, 403, 404, 409), restores exactly one seat in the correct class on success, and leaves booking status and seat counts untouched on any failure. The React frontend sends the logged-in user's id with the request, and the MCP interface is configured to forward the same header (not validated live in this tutorial).

## Who is this tutorial for?

Developers familiar with REST APIs, Python, frontend development and software testing.

## Estimated time

Approximately 45 to 60 minutes, excluding environment setup and additional troubleshooting.

**Repository** 

[Galaxium Travels on GitHub](https://github.com/IBM/galaxium-travels) 

## Prerequisites and setup

You need IBM Bob, the Galaxium Travels repository, Python 3 for the backend and Node.js for the frontend. Install and start the backend from the booking_system_backend directory:

cd booking_system_backend

python -m venv .venv && source .venv/bin/activate

pip install -r requirements.txt

python server.py

The server listens on port 8001. On startup it creates the SQLite database and seeds demo data (10 users, 10 flights and 20 bookings) unless SEED_DEMO_DATA is set to false. Swagger documentation is available at /docs. Run all tests from the booking_system_backend directory, otherwise pytest cannot find conftest.py.

## How the workflow works?

We follow a six-stage workflow. Each stage uses the Bob mode that gives it the least privilege it needs:

1.  Explore (Ask mode): examine the existing cancellation flow and identify security gaps. Ask mode is read-only.
2.  Analyse and recommend (Plan mode): review the options and trade-offs. Plan mode cannot edit application code.
3.  Write the security tests first (Agent mode): tests for 401, 403, 200 and unchanged state. They fail because the fix does not exist yet.
4.  Approve and implement (Agent mode): confirm the scope and ask Bob to make the failing tests pass.
5.  Review automated tests: inspect the diff and the backend and frontend check results.
6.  Validate the running application: send real requests to the REST endpoint and confirm responses, booking status and seat counts.

## Step 1: Explore the existing booking cancellation flow

Open the repository in IBM Bob. Before sending the prompt, switch Bob to Ask mode by choosing Ask in the mode selector (or typing /ask). Ask mode can read files but cannot edit them, so exploring cannot change the code.

### Prompt used in IBM Bob

> I am working on the Galaxium Travels application. I want to strengthen the booking cancellation flow from a security perspective. Please inspect the existing implementation and identify how authentication, user identity, and booking ownership are currently handled. Do not modify any files or implement changes. Focus on understanding the existing behavior and identifying the security requirements for preventing users from cancelling bookings belonging to other users.

### Results from Bob

Bob explored the code (7 searches, 2 folders and 8 files in 15 seconds) and replied with a read-only review that opens with "I made no changes." The investigation identified these files:

| File | Role in the original flow |
|----|----|
| booking_system_backend/server.py | REST endpoint for POST /cancel/{booking_id}; no caller identity |
| booking_system_backend/services/booking.py | cancel_booking: finds the booking, restores the seat, marks it cancelled |
| booking_system_backend/models.py | Booking, Flight and User ORM models, including per-class seat counters |
| booking_system_frontend/src/services/api.ts | cancelBooking: sent the request without any identity |
| booking_system_frontend/src/pages/MyBookings.tsx | Cancel button, confirmation modal and success or error toasts |

Bob traced the original request flow:

1.  The user selects Cancel Booking and confirms the action.
2.  The frontend calls cancelBooking.
3.  The API sends POST /cancel/{booking_id} without any identity header.
4.  The backend calls the cancellation service.
5.  The service retrieves the booking, restores the seat, marks the booking cancelled and commits.

The original flow did not authenticate the caller or verify booking ownership. Anyone who knew a booking id could cancel another user's booking. Bob's review went further and listed 11 weaknesses, including related concerns on the booking-list endpoint, booking creation, the MCP interface and the internal endpoints. We recorded these for later rather than expanding the scope of this change. The screenshots below walk through the review.

![Screenshot](assets/image1.png)

**What this screenshot shows?**

- Mode Ask is shown in the input bar, so the review is read-only. The reply opens with "I made no changes."

- Bob reports what it explored (7 searches, 2 folders, 8 files) and then explains how the system works today.

- Finding 1: the backend has no authentication. There is no JWT, OAuth, password or session library, no auth dependency or middleware, and no endpoint can tell who is calling.

- Finding 2: identity is self-asserted. POST /register takes a name and email, GET /user acts as the login, and the frontend keeps the user object in local storage.

![Screenshot](assets/image2.png)

**What this screenshot shows?**

- Ownership exists in the data (Booking.user_id is a non-null foreign key) but is never checked on cancel.

- POST /cancel/{booking_id} passes only the booking id to cancel_booking(db, booking_id). The service looks the booking up by id, returns BOOKING_NOT_FOUND or ALREADY_CANCELLED, or restores the seat and sets the status to cancelled. Neither function has a caller identity parameter.

- The sequence diagram makes the gap visible: the booking comes back "with user_id, never compared".

- The UI only offers the cancel button for the current user's own bookings, but that is UI filtering. The server does not enforce it.

![Screenshot](assets/image3.png)

![Screenshot](assets/image4.png)

**What this screenshot shows?**

- A table of 11 weaknesses, each with its location and impact. Row 1 is the core problem: broken object-level authorization (IDOR), where anyone can cancel any booking by id and ids are sequential integers.

- The rest are related issues: weak identity proof, client-held identity in localStorage, an unauthenticated booking list, booking creation trusting a client user_id, error responses that leak information, permissive CORS, the MCP server exposing cancellation as a tool, no audit trail or rate limiting, and a concurrency issue in the seat restore.

- Related code paths: the Java hold service calls an unauthenticated /internal/bookings/from-hold endpoint, and the existing tests cover success, not-found and already-cancelled but none cover wrong-owner or unauthenticated cancellation.

- Why it matters: Bob separates the core flaw from related issues. That separation is what lets us keep the fix scoped to cancellation.

![Screenshot](assets/image5.png)

![Screenshot](assets/image6.png)

**What this screenshot shows?**

- Section 3 turns the findings into requirements. The must-haves include server-side authentication (reject unauthenticated cancel with 401), identity taken only from the credential, an ownership check inside the service layer, authorization before any state change, and an atomic status transition.

- Bob recommends the same response for "not found" and "not yours" (404), so booking ids cannot be probed. We revisit this in Step 2.

- Section 4 lists five questions to settle before implementing, and the reply ends with "Switch to Agent mode if you want any of this implemented", so nothing has changed yet.

### What we learned?

We now understand how a cancel request moves through the application and exactly where the ownership check is missing. This gives us a concrete starting point for discussing the requirement with Bob.

**Checkpoint: we understand the current flow and no files have changed.**

## Step 2: Ask Bob to recommend a focused solution

Switch Bob to Plan mode by choosing Plan in the mode selector. Plan mode can read the code and write Markdown plans, but it cannot edit application code. The recommendations stay separate from the implementation until we approve a change and move to Agent mode.

### Prompt used in IBM Bob

> Based on your analysis, propose security tests for the booking cancellation flow before changing the implementation. The tests must cover,
>
> 1\. A request without a valid user identity should return HTTP 401 Unauthorized.
>
> 2\. A request carrying another user's registered identity attempts to cancel their booking. It should return HTTP 403 Forbidden.
>
> 3\. A booking owner should be able to cancel their own booking successfully with HTTP 200 OK.
>
> 4\. Failed cancellation attempts must not change the booking status or the available seat count.
>
> Use the existing project test structure and fixtures. Identify the relevant test files and explain what each test will verify. Do not modify the application implementation. Only propose the test plan and wait for my approval before creating the tests.

### Results from Bob

Bob used its create-plan skill, explored 6 files and 1 folder, and stated at the start of its reply: "I haven't created or modified any files." It then returned a test plan and stopped to ask questions before writing anything.

### The plan Bob proposed

- Reuse the existing structure: pytest.ini (testpaths = tests, `Test*` classes), the db_session fixture (a fresh in-memory SQLite database per test), the client fixture (a FastAPI TestClient with get_db overridden) and the sample-data fixtures.

- Touch three files and add no new test file: tests/conftest.py (new fixtures), tests/test_rest.py (a new TestCancelEndpointSecurity class) and tests/test_services.py (a new TestCancelBookingAuthorization class). The existing cancel tests must also be updated, because they currently call cancel with no identity.

- Add shared fixtures: cancel_scenario (user A as owner, user B as the attacker, a flight with known seat counts and one booked economy booking owned by A), auth_headers(user_id) (the one place that knows how identity is presented) and snapshot_state (returns the booking status and the three seat counters after db_session.expire_all(), so it reads committed state).

- Group the REST tests by the four requirements: 401 for no valid identity (including a client-supplied user_id that must not count as identity), 403 for another user's booking (with no owner details leaked, and a cancelled booking of another user returning 403 rather than 409), 200 for the owner (exactly one seat restored in the correct class, and a second cancel returning 409 with no extra seat), and unchanged state after failed attempts (parametrized over economy, business and galaxium).

- Add service-layer tests so the check holds for every caller, including the MCP tool: the owner succeeds, a non-owner gets an ownership error, a denied attempt has no side effects, ownership is checked before already-cancelled, and passing no user identity (None) is rejected.

### Open questions Bob raised before writing anything

1.  How is identity presented? Bob offered four choices: a Bearer JWT in the Authorization header, with tests minting tokens (this keeps the full set of 401 tests: malformed, tampered, expired and unknown user); an override of a get_current_user FastAPI dependency (simpler, but the token tests are dropped); a session cookie set by a login endpoint; or "approve everything else, I'll decide the identity mechanism later", with the tests written against a single auth_headers stub.
- Error codes: Bob proposed UNAUTHENTICATED for 401 and BOOKING_ACCESS_DENIED for 403, following the existing ErrorResponse shape.
- Service signature: cancel_booking(db, booking_id, current_user_id) with a required argument.
- Scope: whether to add 401 and 403 tests for GET /bookings/{user_id}, /book and /internal/bookings/from-hold. Bob left them out because the request was scoped to cancellation.

### Our decisions

- Cross-user response: HTTP 403, as our prompt asked, instead of Bob's earlier 404 recommendation. See the trade-off below.

- Identity mechanism: still open at this point. We chose Bob's fourth option, "approve everything else, I'll decide the identity mechanism later", so the tests use one shared auth_headers fixture and stay independent of the mechanism. We settle on the X-User-Id header before round 2 of Step 3.

- Scope: cancellation only, and test files only. Bob does not change application code at this stage. The other endpoints stay out of scope and become next steps.

- Still open: the error codes and the cancel_booking signature. Bob proposed UNAUTHENTICATED, BOOKING_ACCESS_DENIED and current_user_id, and asks us to confirm them at the end of Step 3. We answer in Step 4.

### HTTP 403 or HTTP 404 for cross-user attempts?

Bob's Ask-mode review recommended 404 for "not yours", so booking ids cannot be probed (Step 1). Our test-plan prompt asked for 403 Forbidden instead, so Bob's plan uses 403. 403 gives clearer authorization feedback but reveals that the booking exists, while 404 conceals more. We chose 403. Your choice should follow your own security and API design requirements. To limit leakage either way, the 403 message names no owner, and ownership is checked before already-cancelled, so a non-owner learns nothing about the booking's status.

![Screenshot](assets/image7.png)

**What this screenshot shows?**

- Mode Plan is shown in the input bar, with the test-plan prompt above it. Bob shows "Used skill create-plan" and "Explored 6 files, 1 folder".

- Bob states up front that it has not created or modified any files, and that it read conftest.py, test_rest.py, test_services.py and pytest.ini to ground the plan.

- It lists the existing test structure it will reuse: the pytest.ini conventions and the db_session, client and sample-data fixtures.

![Screenshot](assets/image8.png)

**What this screenshot shows?**

- A "Files to touch" table: new fixtures in conftest.py, a new TestCancelEndpointSecurity class in test_rest.py, a new TestCancelBookingAuthorization class in test_services.py, and updates to the existing cancel tests.

- Bob says it does not propose a new test file, and it lists the proposed fixtures, starting with cancel_scenario (two users, a flight with known seat counts and a booked booking owned by user A).

- Why it matters: the change to the tests is small, visible and follows the project's conventions before anything is written.

![Screenshot](assets/image9.png)

![Screenshot](assets/image10.png)

![Screenshot](assets/image11.png)

**What this screenshot shows?**

- Each of your four requirements has its own table of test names and what each test verifies: no valid identity returns 401, another user's booking returns 403, the owner can cancel with 200, and failed attempts do not change state.

- Some tests go beyond the happy path: a forged user_id in the body or query must not bypass ownership, a cancelled booking of another user returns 403 rather than 409, and the owner's second cancel returns 409 without an extra seat.

- The "unchanged state" tests compare a snapshot of the booking status and all seat counters, are parametrized over economy, business and galaxium, and include repeated forbidden attempts and other flights and bookings. A service-layer table follows, including a test that passing None as the user is rejected.

- Why it matters: the test names read as requirements, so we can review the behaviour before any test code exists.

![Screenshot](assets/image12.png)

**What this screenshot shows?**

- Bob stops before writing anything and asks four questions: how identity is presented, the error codes (UNAUTHENTICATED and BOOKING_ACCESS_DENIED), the service signature (current_user_id) and the scope.

- The identity question has four answer choices, and two of them spell out the trade-off. The Bearer JWT keeps the full set of 401 tests. The dependency override is simpler but drops the malformed, tampered and expired token tests. The other two choices are a session cookie set by a login endpoint, and "approve everything else, I'll decide the identity mechanism later".

- Why it matters: this is the human decision point. Bob does not guess the identity mechanism, and our answer shapes the fixtures and the tests.

![Screenshot](assets/image13.png)

**What this screenshot shows?**

- Section 6, "Design points the tests encode": the check order is authenticate (401), look up the booking (404), check ownership (403), check status (409), then mutate. Failures never change state, and ownership is enforced in the service, not only in the route, which is what protects the auto-generated MCP tool.

- Section 7, "Expected outcomes": every new test fails until the implementation exists, and the existing cancel tests will need to send the owner's identity once authentication lands. Bob also flags "a conflict with my earlier advice": it recommended 404 for "not yours", we specified 403, so the plan uses 403 and relies on checking ownership before status to limit leakage.

### What we learned?

- Authentication: establishing who the caller is.
- Authorization: deciding whether that caller may cancel this booking.

The service-layer ownership check enforces authorization. The X-User-Id header does not reliably establish identity, because the client controls it. Enforcing ownership while being honest about this limitation is the point of the demonstration.

## Step 3: Write the security tests first

In Step 2 Bob proposed the tests and we approved the plan, but we left the identity mechanism open. We now write the tests first, in two rounds, before any production code changes. Round 1 writes the REST security tests against a shared auth_headers stub and runs them against the original application. Round 2 points that fixture at a demonstration X-User-Id header, adds the service-layer tests and runs everything again. In both rounds the tests must fail, because the fix does not exist yet. Step 4 is finished when they pass.

Bob is in Plan mode at this point. Running tests needs a shell, so Bob asks to switch to Agent mode itself and says it will edit only test files. The prompts keep the scope limited to tests.

### Prompt used in IBM Bob (round 1)

> Proceed with creating the security tests using a shared auth_headers fixture as an abstraction for user identity. Keep the tests independent of the actual authentication mechanism. Only modify test files. Do not change application source code. Cover missing identity (401), invalid or unknown identity (401), cross-user cancellation (403), successful owner cancellation (200), and verify that failed attempts do not modify booking status or seat availability. Once the tests are created, run them against the original implementation. Do not fix any failures. Show me the results and wait for my approval before implementing changes.

### Results from round 1

Bob switched to Agent mode, added the 27 REST security tests and the shared fixtures, and ran the full suite against the unchanged implementation without fixing anything. Confirm with git status that only files under tests/ changed. Bob reported:

- Result: 21 failed, 78 passed. Bob counts the 6 new tests that already pass (owner cancellation and normal behaviour) among the 78. Round 2 breaks the 78 down as 72 existing tests plus those 6.
- The 21 failures cover missing identity, invalid identity and cross-user cancellation, which are the vulnerabilities themselves. The "changes nothing" tests fail too, because a failed attempt currently changes the booking status and the seat count.
- The mismatches are exactly what we expect: 200 instead of 401 or 403 (any caller can cancel any booking, the IDOR from Step 1), 404 instead of 401 for a missing booking with no credentials, and 409 instead of 403 for another user's already-cancelled booking.
- Bob skipped the service-layer tests, because they need a new cancel_booking signature that depends on the undecided identity mechanism. It also noted that the two existing cancel tests send no identity and will need updating, and it admitted one call to a tool that does not exist, which had no effect.

![Screenshot](assets/image14.png)

![Screenshot](assets/image15.png)

![Screenshot](assets/image16.png)

**What these screenshots show?**

- The prompt asks for tests only: a shared auth_headers fixture, no change to application code, a run against the original implementation, and no fixes. Bob says running tests needs a shell, so it switches from Plan mode to Agent mode and states that it will edit only test files.

- Result: 21 failed, 78 passed. The failures are the missing-identity, invalid-identity and cross-user tests, plus the "changes nothing" tests.

- "What changed" lists the new fixtures. auth_headers is the single identity stub, and only this fixture changes once a mechanism is chosen. A table maps each requirement to its tests and to today's result.

- "What the failures show": 200 instead of 401 or 403 is the IDOR from Step 1, a failed attempt currently changes the booking and the seat count, 404 instead of 401 reveals whether a booking exists, and 409 instead of 403 reveals another user's booking status.

- "Things to know": the service-layer tests were skipped because they depend on the undecided mechanism, the old cancel tests will need an identity later, and the "owner succeeds" tests pass today only because the server ignores the header.

- Bob stops and asks which identity mechanism we want and whether to add the service-layer tests. This is the approval gate.

### Prompt used in IBM Bob (round 2)

> Before implementation, please complete the test-first stage.
>
> 1\. Keep the existing REST security tests.
>
> 2\. Add service-layer tests covering booking ownership, successful owner cancellation, cross-user cancellation and unchanged booking/seat state after failed attempts.
>
> 3\. Align the shared auth_headers fixture with the previously selected X-User-Id trusted-header approach, while keeping the test cases independent of the authentication mechanism.
>
> 4\. Only modify test files.
>
> 5\. Run the tests against the original application implementation.
>
> 6\. Show the test results and confirm that no application source files were changed.
>
> Do not implement or fix anything yet. Wait for my approval.

### Results from round 2

Bob changed only test files and ran the full suite against the unmodified application, without fixing anything. It reported 42 failed and 78 passed: 21 REST failures and 21 service failures.

- tests/conftest.py: auth_headers(user_id) now returns `{"X-User-Id": "<id>"}` and invalid_auth_headers returns {"X-User-Id": "not-a-valid-user-id"}. No test builds a header itself, so a later switch to JWT or sessions touches only these two fixtures.

- tests/test_rest.py: TestCancelEndpointSecurity is unchanged, with 27 cases.

- tests/test_services.py: a new TestCancelBookingAuthorization class with 21 cases. Every call goes through one helper, _cancel_as(db, booking_id, user_id), so the signature is a single seam. The tests cover owner success in all three seat classes, a cross-user attempt, a missing or unknown identity, and unchanged state after failures.

| Suite                                 | Passed | Failed |
|---------------------------------------|--------|--------|
| Existing tests (before Bob's changes) | 72     | 0      |
| REST security tests                   | 6      | 21     |
| Service authorization tests           | 0      | 21     |
| Total                                 | 78     | 42     |

The REST failures are the same 21 as before, because the server returns 200, 404 or 409 where the tests expect 401 or 403. The 6 passing REST tests cover owner success, a repeated cancel and a 404 for an unknown booking, and they pass only because the server ignores the header. All 21 service tests fail with TypeError: cancel_booking() takes 2 positional arguments but 3 were given.

Bob adds a caveat: the service failures come from the missing signature, not from the missing ownership check. The "state unchanged" service tests fail before they reach any assertion. They show real behaviour only once cancel_booking accepts the caller id, and adding the parameter without the check should make them fail on the actual security assertions.

Bob also lists its assumptions: the signature cancel_booking(db, booking_id, current_user_id), the error codes UNAUTHENTICATED and BOOKING_ACCESS_DENIED defined as constants at the top of the service tests, and that either code is accepted for an unknown user at the service layer. git status lists only the three test files, and a filter for any path outside tests/ returned none. Bob stops and asks us to confirm the signature, the two error codes and that X-User-Id is validated against the users table.

![Screenshot](assets/image17.png)

![Screenshot](assets/image18.png)

![Screenshot](assets/image19.png)

**What these screenshots show?**

- The first image shows the round 2 prompt and the 42 failed, 78 passed headline, with 21 REST and 21 service failures, then the fixture change to the X-User-Id header.

- The second shows the new service-layer class and the results table. The 72 existing tests all pass, so the new tests did not break anything.

- The third shows why the service tests fail (a TypeError, not yet a real security assertion), the assumptions Bob made, and git status listing only conftest.py, test_rest.py and test_services.py.

- Bob ends by asking for approval of the signature, the two error codes and the header validation. This is the human decision point before Step 4.

The shared fixtures in tests/conftest.py keep the tests independent of how identity is sent (final form, after round 2):

| Fixture | Purpose |
|----|----|
| auth_headers | Factory returning the headers that identify a given user id. The only place that knows identity is an X-User-Id header. |
| invalid_auth_headers | Headers carrying an identity that can never be valid (a non-numeric id). |
| make_cancel_scenario | Builds two users, two flights and one booking per user, so collateral changes to other data can be detected. |
| cancel_scenario | Default scenario: a booked economy booking owned by the owner user. |
| snapshot_state | Captures every booking status and every seat counter, so tests can prove a rejected request changed nothing. |

To reproduce the red result yourself, stash the production changes (or run before Step 4) and run the two focused commands. Against the original application they fail for the expected reasons:

```bash
cd booking_system_backend
pytest tests/test_rest.py -k CancelEndpointSecurity
pytest tests/test_services.py -k CancelBookingAuthorization
```

### What we learned?

A failing test proves the gap is real and gives a clear definition of done: the fix is finished when these tests pass. The tests also protect the behaviour later, because a future change that removes the ownership check will fail them.

**Checkpoint: the security requirement exists as 42 failing tests, only test files changed, and Bob is waiting for our approval.**

## Step 4: Approve the approach and ask Bob to implement it

With failing tests in place, Bob has asked us to confirm three things: the cancel_booking signature, the two error codes and that X-User-Id is validated against the users table. Our prompt answers them. We keep the demonstration X-User-Id header and HTTP 403, we name the caller argument user_id instead of Bob's current_user_id, and we use FORBIDDEN_BOOKING_ACCESS instead of BOOKING_ACCESS_DENIED. Bob stays in Agent mode because it now needs to edit production code. The change is complete only when the Step 3 tests pass.

### Prompt used in IBM Bob

> The test-first stage is complete. The security tests have been run against the original, unmodified application.
>
> Now implement booking cancellation authorization using these decisions:
>
> • Identity: Use X-User-Id and validate it against the users table. Return HTTP 401 if missing, invalid, or unregistered. This is a demo mechanism, not production-grade authentication.
>
> • Authorization: Update the service signature to cancel_booking(db, booking_id, user_id). Verify booking ownership before making changes. Return FORBIDDEN_BOOKING_ACCESS with HTTP 403 for non-owners.
>
> • State integrity: Failed attempts must not change booking status or seat availability. Owners must be able to cancel successfully. Preserve existing missing-booking and already-cancelled behaviour.
>
> Implementation and validation:
>
> 1\. Review existing code and test fixtures before changing anything.
>
> 2\. Keep changes limited to cancellation authorization. Do not weaken or skip tests.
>
> 3\. Update the frontend to send X-User-Id if needed, and document the trusted-header limitation.
>
> 4\. Run REST security tests, service authorization tests, and the full backend suite.
>
> 5\. Report test results, remaining failures, modified files, and the changes made.
>
> Do not claim completion unless the tests actually pass.

This prompt is deliberately structured. It states the decisions already made in Step 2, sets the boundaries (limited scope, no weakened or skipped tests), lists the validation to run, and defines what the final report must contain. The last line makes completion depend on the tests actually passing, not on Bob's own summary.

### Results from Bob

### Service layer

In booking_system_backend/services/booking.py, cancel_booking now takes the caller's user_id. It rejects a missing identity, looks up the booking, then checks ownership before the already-cancelled check and before any booking status or seat count is modified. A cross-user attempt returns FORBIDDEN_BOOKING_ACCESS. The 403 message says only that permission is missing and never names the owner.

```python
if booking.user_id != user_id:
    return ErrorResponse(error="Forbidden", error_code="FORBIDDEN_BOOKING_ACCESS", details="You do not have permission to cancel this booking.")
if booking.status == "cancelled":
    return ErrorResponse(error="Booking already cancelled", error_code="ALREADY_CANCELLED", ...)
```

### Identity dependency

In booking_system_backend/server.py, the get_current_user_id dependency reads the X-User-Id header, rejects blank or non-integer values, and confirms the user exists in the users table. Every failure returns HTTP 401 with error_code UNAUTHENTICATED.

### REST endpoint

POST /cancel/{booking_id} injects the dependency and maps service error codes to HTTP statuses. Any code not listed falls through to 409.

| Error code | HTTP status | When it happens |
|----|----|----|
| UNAUTHENTICATED | 401 | X-User-Id is missing, not an integer, or not a registered user |
| FORBIDDEN_BOOKING_ACCESS | 403 | The booking belongs to a different user |
| BOOKING_NOT_FOUND | 404 | No such booking (checked after authentication) |
| ALREADY_CANCELLED | 409 | The owner cancels a booking that is already cancelled |

### Frontend

In booking_system_frontend/src/services/api.ts, cancelBooking now takes the booking id and the user id and sends the user id in the X-User-Id header. In src/pages/MyBookings.tsx, handleConfirmCancel passes the logged-in user's id to it and shows the backend's error details in a toast on failure.

```typescript
export const cancelBooking = async (bookingId: number, userId: number) => {
  const response = await api.post(`/cancel/${bookingId}`, undefined,
    { headers: { 'X-User-Id': String(userId) } });
  return response.data;
};
```

### MCP interface

The MCP server is generated from the FastAPI routes, so cancel_booking is exposed to AI agents automatically. FastApiMCP is now created with headers=["authorization", "x-user-id"], so the identity header is configured to be forwarded to the API. We did not run a live MCP cancellation request, so this forwarding is configured but not validated. If you use the MCP interface, test it separately and confirm that the MCP client sends X-User-Id.

### Documentation

The backend README now documents the error table for POST /cancel/{booking_id} and states that X-User-Id is a demonstration header, not production authentication. Anyone who can reach the API and knows or guesses a user id can send it. Replace it with signed tokens or server-side sessions before production use, and only expose the header where a trusted layer sets it.

![Screenshot](assets/image20.png)

![Screenshot](assets/image21.png)

**What these screenshots show?**

- Bob's closing summary: cancellation is authorized and the full backend suite is 120 passed, 0 failed. A table compares each run with its state before the fix: the 27 REST security tests (21 were failing), the 21 service tests (21 were failing), the full suite (42 were failing), a clean frontend tsc -b, clean ESLint on the two changed frontend files, and Ruff.

- Bob reports "Remaining failures: none." It also lists what it did not check: it did not run the frontend end to end in a browser, did not run the e2e suite in e2e/, and did not check whether that suite calls /cancel.

- Bob is honest about Ruff. Its own change introduced one error, an out-of-order import in server.py, and it fixed it. The other 4 errors (in seed.py, services/booking.py line 83 and services/flight.py) were already there in a stashed baseline run, so Bob left them alone as unrelated to the task. The second image, "What changed", lists the backend, frontend and docs changes file by file, and the status bar shows 8 files changed.

- Why it matters: Bob reports its test results and its gaps, which is what the prompt asked for. We still verify them independently in Step 5. The "Not checked" line is a real gap, so we closed it ourselves: a search of the e2e/ folder finds no reference to cancel, so that suite cannot break from the new header requirement. Run it yourself if your project's e2e suite does call /cancel.

### Test results and modified files

Bob's own report is in the screenshots above. The tables below restate it and add what we verified ourselves in Step 5. The existing cancellation tests changed only in how they call the code: they now pass the caller's identity, because the endpoint and the service signature require it, and their assertions are unchanged. The three groups of tests the prompt asked for give:

| Test group | Command | Result |
|----|----|----|
| REST security tests | pytest tests/test_rest.py -k CancelEndpointSecurity | 27 passed |
| Service authorization tests | pytest tests/test_services.py -k CancelBookingAuthorization | 21 passed |
| Full backend suite | pytest -q | 120 passed, 1 warning |

Remaining failures: none, both in Bob's report and in our own re-run. The single warning is an httpx deprecation notice raised by the FastAPI test client and is unrelated to this change. Bob also reported a clean tsc -b (a project build check). In Step 5 we run tsc -p tsconfig.app.json --noEmit instead, which type-checks the app sources without writing output. Both passed in our runs. Bob also reported clean ESLint on the two changed frontend files, which we confirm in Step 5. Its Ruff result (4 errors that were already there) comes from Bob's own run, which we did not repeat.

### Modified files

| File | Change |
|----|----|
| booking_system_backend/server.py | Added get_current_user_id (X-User-Id validated against the users table, 401 on failure); cancel endpoint now depends on it and maps FORBIDDEN_BOOKING_ACCESS to 403; MCP configured to forward x-user-id (not validated live) |
| booking_system_backend/services/booking.py | cancel_booking(db, booking_id, user_id): ownership check before any change; missing-booking and already-cancelled behaviour preserved |
| booking_system_backend/tests/conftest.py | New fixtures: auth_headers, invalid_auth_headers, make_cancel_scenario, cancel_scenario, snapshot_state |
| booking_system_backend/tests/test_rest.py | New TestCancelEndpointSecurity class; existing cancel tests now send the caller's identity (assertions unchanged) |
| booking_system_backend/tests/test_services.py | New TestCancelBookingAuthorization class; existing cancel tests pass the owner's user id (assertions unchanged) |
| booking_system_backend/README.md | Documents the 401, 403, 404 and 409 outcomes and the demonstration-header limitation |
| booking_system_frontend/src/services/api.ts | cancelBooking(bookingId, userId) sends the X-User-Id header; comment notes it is not real authentication |
| booking_system_frontend/src/pages/MyBookings.tsx | Passes the logged-in user's id to cancelBooking and guards against a missing user |

No other files changed. Unrelated endpoints (GET /bookings/{user_id}, POST /book, `/internal/*`) are untouched.

### Review the implementation

Before treating the change as complete, inspect the real diff with git diff and check that it matches the approved scope. Pay particular attention to:

- Whether the ownership check runs before any mutation.
- Whether the REST endpoint maps each error to the intended status.
- Whether the frontend sends the identity header on the cancellation call.
- Whether both successful and unsuccessful cases are covered by tests.
- Whether unrelated endpoints stay outside the change. GET /bookings/{user_id}, POST /book and the `/internal/*` endpoints are intentionally still unauthenticated.

**Checkpoint: the changes match the approved scope and the demonstration-header limitation is documented.**

## Step 5: Review the automated test results

We confirm that the Step 3 security tests now pass, and we check the remaining behaviour through the full backend suite and the frontend checks. Do not rely on Bob's summary alone: run the commands yourself.

### Commands used

```bash
# from booking_system_backend
.venv/bin/python -m pytest -q
# from booking_system_frontend
npx tsc -p tsconfig.app.json --noEmit
npx eslint src/services/api.ts src/pages/MyBookings.tsx
```

### Results

| Check | Scope | Result |
|----|----|----|
| pytest tests/test_rest.py -k CancelEndpointSecurity | REST security tests | 27 passed |
| pytest tests/test_services.py -k CancelBookingAuthorization | Service authorization tests | 21 passed |
| pytest -q | Full backend suite | 120 passed, 1 warning (httpx deprecation notice from the test client) |
| pytest -k "cancel or Cancel" | All cancellation tests: the 48 new security tests above plus the existing cancel tests | 53 passed |
| npx tsc -p tsconfig.app.json --noEmit | Frontend type check | No errors |
| npx eslint src/services/api.ts src/pages/MyBookings.tsx | Edited frontend files | No findings |

The backend tests verify the cancellation logic and related behaviour. The frontend checks validate TypeScript and lint rules but do not prove that the complete UI flow works end to end.

![Screenshot](assets/image22.png)

![Screenshot](assets/image23.png)

**What this screenshot shows?**

- The first image shows pytest -q finishing with 120 passed, including every security test written in Step 3. The one warning is an httpx deprecation notice raised by the FastAPI test client and is unrelated to this change. The second image shows the two focused runs: 27 REST security tests passed and 21 service authorization tests passed.

- The first image also shows tsc and eslint finishing cleanly (tsc: OK and eslint: OK), which means no type errors and no lint findings in the edited frontend files.

- Limit: these checks do not prove the complete UI flow works end to end. Step 6 checks the running endpoint.

### What the results tell us?

The backend suite passes, including every security test written in Step 3, and the edited frontend files type-check and lint cleanly. Record the actual output of your own run, and distinguish passing checks from behaviour that has not been tested.

## Step 6: Validate the REST cancellation flow

Automated tests are important, but we also verify the running REST endpoint. Bob stays in Agent mode because it needs to start the backend and run commands, and the prompt keeps application code read-only.

### Prompt used in IBM Bob

> Can you help me validate the booking cancellation flow in the running application? I want to verify the 401, 403, and 200 responses and confirm that a failed cancellation does not change the booking status or seat counts. Please guide me through the validation step by step, starting with checking the application and selecting a test booking. Do not make any further code changes unless we identify an issue.

### Choose which database to use?

A successful cancellation changes data. In our run we used the real server on port 8001. Each run adds one booking and restores the seat on cancel, so economy seats return to their starting value, and the sequence is safe to repeat. The booking list grows by one each time. If you want a clean database, run the server against a temporary copy with demo seeding disabled instead. db.py reads the DATABASE_URL environment variable, and server.py reads SEED_DEMO_DATA. This step is optional:

```bash
cp booking.db /tmp/galaxium_validation.db
DATABASE_URL=sqlite:////tmp/galaxium_validation.db SEED_DEMO_DATA=false python server.py
```

### Create a test booking

Create a fresh booking for the test, so the run is repeatable and does not depend on existing data. In our recorded example run, we booked an economy seat on flight 1 for user 1 (Alice), which became booking 26. Flight 1 had 6 economy seats before booking and 5 after, plus 2 business and 0 galaxium seats. User 2 acts as the non-owner. Your booking id will differ, so note the booking_id in the response and store it in a shell variable. Do not paste a placeholder such as `<ID>` into zsh, because it treats the angle brackets as redirection and the command fails.

```bash
curl -s -X POST http://localhost:8001/book -H "Content-Type: application/json" -d '{"user_id": 1, "name": "Alice", "flight_id": 1, "seat_class": "economy"}'
ID=26 # replace 26 with the booking_id returned above
```

### Example requests

**Missing identity (expect 401)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID
```

**Invalid identity (expect 401)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: abc"
```

**Unregistered user (expect 401)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 999"
```

**Non-owner cancellation: user 2 on user 1's booking (expect 403)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 2"
```

Check the booking is still booked and the seat counts are unchanged before continuing.

**Owner cancellation: user 1 (expect 200)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 1"
```

**Owner cancels again (expect 409)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 1"
```

**Non-owner on a cancelled booking (expect 403)**

```bash
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 2"
```

**Non-existent booking (expect 404)**

```bash
curl -i -X POST http://localhost:8001/cancel/9999 -H "X-User-Id: 1"
```

### What we verified

Results from our run: booking 26, owned by user 1, on flight 1, with user 2 as the non-owner. Your booking id will differ.

| No. | Request | Expected | Observed |
|----|----|----|----|
| 1 | POST /cancel/26, no header | 401 | 401 |
| 2 | X-User-Id: abc | 401 | 401, header is invalid |
| 3 | X-User-Id: 999 | 401 | 401, not a registered user |
| 4 | X-User-Id: 2 (non-owner) | 403 | 403 FORBIDDEN_BOOKING_ACCESS; booking still booked, economy seats still 5 |
| 5 | X-User-Id: 1 (owner) | 200 | 200, status cancelled; economy seats 5 to 6 |
| 6 | X-User-Id: 1 again | 409 | 409 ALREADY_CANCELLED |
| 7 | X-User-Id: 2 on the cancelled booking | 403 | 403, ownership checked before status |
| 8 | POST /cancel/9999, X-User-Id: 1 | 404 | 404 BOOKING_NOT_FOUND |

![Screenshot](assets/image24.png)

**What this screenshot shows?**

- The script creates a fresh booking, which is booking 26 here, and prints its status and the seat counts for flight 1 before any cancel request.

- The first four codes are the rejected requests: 401, 401 and 401 for a missing, invalid and unregistered identity, then 403 for the non-owner (user 2).

- After those four failures the booking is still booked and economy seats are still 5. This is the key evidence: failed attempts change nothing.

- The owner's request returns 200. The booking becomes cancelled and economy seats go from 5 to 6, so exactly one seat is restored.

- The last three codes are the edge cases: 409 for a repeated cancel, 403 for a non-owner on a cancelled booking (ownership is checked before status), and 404 for a booking that does not exist.

![Screenshot](assets/image25.png)

**What this screenshot shows?**

- The script above shows only status codes. These full responses show the headers and JSON error bodies behind them. They come from a second run that created a different booking (booking 28), so the booking id in this screenshot differs from booking 26 in the script screenshot above. Use the booking_id from your own run.

- The 401 response carries error_code UNAUTHENTICATED, and its details text says why: "The X-User-Id header is required." A non-numeric or unregistered id gets the same error code with a different details message.

- The 403 response carries FORBIDDEN_BOOKING_ACCESS with the generic message "You do not have permission to cancel this booking." It does not reveal who owns the booking.

- The 200 response returns the booking with status cancelled. The 409 response carries ALREADY_CANCELLED, and its details text says the booking is already cancelled and cannot be cancelled again.

- Optional: curl -i -X POST http://localhost:8001/cancel/$ID -H "Authorization: Bearer 1" also returns 401, which shows that only the X-User-Id header counts as identity.

### What the results demonstrate?

- Requests without valid identity information were rejected.
- A user could not cancel another user's booking, and the failed attempt left the booking status and seat counts unchanged.
- The owner could cancel, and exactly one economy seat was restored (5 to 6).
- A repeated cancel returned 409 and did not restore a second seat.
- Ownership is checked before the cancelled state, so a non-owner gets 403 and learns nothing about the booking's status.

**Checkpoint: we have recorded the real REST behaviour and its effect on booking state, separate from the automated test results.**

### All curl commands used in the validation

This is the complete list, in the order we ran them, so you can repeat the validation from top to bottom. It assumes the backend is running on port 8001. Each run creates its own booking (booking 26 in our run, owned by user 1 on flight 1, with user 2 as the non-owner), so set ID to the booking_id you get. Do not type `<ID>` literally in zsh.

**A. Create a fresh booking and check the state before testing**

```bash
# flight 1 seat counts before booking (economy 6 in our run)
curl -s http://localhost:8001/flights
# create a booking for user 1 on flight 1 and note the booking_id (26 in our run)
curl -s -X POST http://localhost:8001/book -H "Content-Type: application/json" -d '{"user_id": 1, "name": "Alice", "flight_id": 1, "seat_class": "economy"}'
ID=26 # replace 26 with your booking_id
# the booking is "booked" and flight 1 economy seats are now 5
curl -s http://localhost:8001/bookings/1
curl -s http://localhost:8001/flights
```

**B. Requests that must be rejected (401 and 403)**

```bash
# 1. missing identity -> 401
curl -i -X POST http://localhost:8001/cancel/$ID
# 2. invalid identity -> 401
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: abc"
# 3. unregistered user -> 401
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 999"
# 4. non-owner (user 2 cancelling user 1's booking) -> 403
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 2"
```

**C. Confirm the failed attempts changed nothing**

```bash
# the booking must still be "booked"
curl -s http://localhost:8001/bookings/1
# flight 1 economy seats must still be 5
curl http://localhost:8001/flights
```

**D. The owner cancels (200) and the seat is restored**

```bash
# 5. owner cancels -> 200, status becomes "cancelled"
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 1"
# flight 1 economy seats must now be 6 (one seat restored, other classes unchanged)
curl http://localhost:8001/flights
```

**E. Edge cases (409, 403 and 404)**

```bash
# 6. owner cancels again -> 409 ALREADY_CANCELLED, no second seat restored
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 1"
# 7. non-owner on the cancelled booking -> 403 (ownership is checked before status)
curl -i -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 2"
# 8. booking that does not exist -> 404 BOOKING_NOT_FOUND
curl -i -X POST http://localhost:8001/cancel/9999 -H "X-User-Id: 1"
```

**Tip: status code only**

Add -s -o /dev/null -w "%{http_code}\n" to any cancel request to print only the HTTP status. For example:

```bash
curl -s -o /dev/null -w "%{http_code}n" -X POST http://localhost:8001/cancel/$ID -H "X-User-Id: 2"
```

Each run creates its own booking, so you can repeat the whole sequence. Booking ids and the booking list grow, but seat counts return to their starting values after the owner cancels. To avoid leftovers in your real database, validate against a temporary copy through DATABASE_URL, as described in Step 6.

## Conclusion

In this tutorial, we used IBM Bob to design, test and fix a missing booking ownership check in the Galaxium Travels cancellation flow, moving each stage of the work as early in the lifecycle as we could. We explored the code in read-only Ask mode, evaluated options in Plan mode, wrote failing security tests before any production code changed, approved a focused implementation, and validated the result through automated tests and REST checks.

The backend suite reported 120 passing tests, 53 of them covering cancellation, and runtime validation confirmed that unauthorized cancellation attempts were rejected without changing booking status or seat availability. The modes kept design separate from code, the tests turned the security requirement into something executable, and we stayed responsible for approving changes and verifying results.

## Next steps

- Replace the demonstration header with signed tokens or server-side sessions before using the approach beyond a demonstration. Only get_current_user_id and the auth_headers fixtures should need to change.
- Address the related access-control gaps in separate, scoped changes: GET /bookings/{user_id}, POST /book, the `/internal/*` endpoints and the MCP tools that wrap them.
- Add a test for cancelling a booking whose flight row no longer exists and decide what the correct behaviour should be.

## Troubleshooting

| Symptom | Solution |
|----|----|
| pytest cannot find conftest.py | Run tests from the booking_system_backend directory, not the repository root. |
| Address already in use on the server port | Stop the existing process (lsof -ti:8001 \| xargs kill) or start the server on another port. |
| Owner gets 403 on their own booking | X-User-Id does not match the booking's user_id. Check it with GET /bookings/{user_id}. |
| Database changed after validation | You validated against the real booking.db. Do not delete booking.db to clean up, because that discards all data. Instead, restore it from a backup copy made before validation, or repeat the validation against a temporary copy by setting DATABASE_URL. |
