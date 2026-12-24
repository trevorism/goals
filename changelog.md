## 0.18.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 0.17.0

Fetch one app token per instance with micronaut-utility-beans 3.0.2 (secure-http-utils 3.4.0): concurrent callers share
it and it is refreshed a minute before it expires, instead of one token per concurrent request. Each instance accepts up
to 20 concurrent requests, up from App Engine's default of 10, so a normal page load stays on one instance instead of
starting new ones. Acceptance tests use secure-http-utils 3.4.0.

## 0.16.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1 and micronaut-ui-auth 2.0.1. Acceptance tests use gson 2.15.0.
Frontend: axios 1.23.0, cypress 16.7.0, eslint-plugin-vue 10.14.0 and vite 8.4.5.

## 0.15.0

Trust only auth's published key set for access and session tokens (micronaut-utility-beans 3.0.0 and micronaut-ui-auth
2.0.0): tokens signed with the former shared HS512 key are refused, and the key set loads at startup and refreshes in
the background, so requests never fetch keys themselves.

## 0.14.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

## 0.13.0

- Daily yes/no habits can have a times-per-week goal, such as "run 3× a week". Each week counts as met once it reaches that many Yes days, and as missed once it can no longer get there; weeks still open are left out. Cards show "3 of 4 weeks met · this week 2 of 3", the chart shows Yes days per week against the goal, and streaks count weeks.
- Numbers and scales can aim for "at least" or "at most" the target each time, such as at least 4 family meals a week. The score is the share of recent values that reached the target, with no plan line or projected progress.

## 0.12.0

- Unrecorded days no longer count as No. Yes/no adherence is the share of Yes over the days you recorded, shown as "31% yes on 13 of 22 days recorded", with "(partial data)" when fewer than half are recorded. Streaks skip unrecorded days, and adjustment comparisons count only recorded days.
- Sub-goals without data are left out of their parent's progress instead of counting as 0%. The goal page says how many started sub-goals have no data yet; sub-goals that haven't started aren't counted.
- "Today" for progress is your local day, from your profile timezone, so this evening's unrecorded habits don't count against you after midnight UTC.
- Numeric and scale metrics show the rate needed to reach the target and the rate over the last two weeks ("needs −1.3 lb/wk · last 2 weeks 0.0 lb/wk"). When the recent trend has stalled, the card and the dashboard name the required rate instead of the all-data projection.
- Metrics can be paused with the new Active switch: a paused metric leaves Today and its goal's progress, and its card is greyed out.
- Measured metrics are removed: the billing paying-customers measurement, `GET /api/measurement`, the daily tick and `POST /api/collect/*`. Every value is recorded in goals.
- The dashboard's effort headline now reads "Effort 40% across sub-goals and habits".

## 0.11.0

- Goals no longer asks questions in prompt. Every value is recorded in goals, on the Today page or the goal page, or measured automatically, so there is one place to record each metric.
- "Ask me in prompt" is gone from the metric form. Metrics that used it open as "I enter it myself", and they show on Today when due.
- The "Needs you" strip keeps goals past their end date; the unreadable-answer and unanswered-questions items went with prompt.
- The daily tick now only records measured metrics. `POST /api/collect/provision` only creates the tick schedule, and `POST /api/event/questionAnswered` is removed.
- Values already recorded through prompt stay in each metric's history.

## 0.10.0

- Metrics can be measured automatically: choose "Measured automatically" and pick a measurement, and the daily tick records its value once per day, week or month. Measured metrics stay off the Today page.
- The first measurement is paying customers from billing: distinct customers with a confirmed real-money payment (Stripe or a mainnet network). Only admins can use it, and only when acting as themselves, not through delegation.
- Measurements are defined in code, so goals never reads a service or path a user types in.
- New route `GET /api/measurement` lists the measurements you can use. The tick result adds a `measured` count.

## 0.9.0

- Delegation: on the new Settings page, give another identity (such as the Claude MCP `agent`) read or read-and-edit access to your goals. It acts for you by adding `?onBehalfOf=<your id>` to its requests. Delegates can never delete, and you can revoke access at any time.
- Goals and values a delegate creates show who added them.
- New routes: `GET/POST /api/delegate`, `DELETE /api/delegate/{id}`, `GET /api/delegate/granted`.

## 0.8.1

- Errors now show the real reason instead of "Bad Request", e.g. "A sub-goal's dates must fall within its parent's: Oct 3, 2026 – Nov 7, 2026".
- The sub-goal form shows the parent's date range and checks it before saving.
- Rejected requests are logged with their reason.

## 0.8.0

- The home page is now a quiet dashboard. Each goal shows its status, progress against the plan, time elapsed, and one headline, such as the projected end value of its most concerning metric or the share of Yes answers for a habit.
- A "Needs you" strip appears only when something is stuck: an answer goals couldn't record, three or more unanswered prompt questions in a row, or an active goal past its end date.
- New route `GET /api/dashboard`.

## 0.7.0

- Numeric metrics are asked in prompt as number questions with their unit, so you answer in a number input instead of free text. Answers use prompt's numeric value. Needs prompt 1.3.0.

## 0.6.1

- Fix provisioning: the base URL lost its `https:` because Micronaut reads every `:` in an inline placeholder default as another fallback. The URL is now a constant in code.

## 0.6.0

- Metrics can be collected through prompt: choose "Ask me in prompt" and goals sends you one private question per day, week or month, with Yes/No, scale or choice buttons, or a text reply for numbers.
- Answers are recorded automatically after goals checks them with prompt. Unanswered periods become missed, and unreadable answers are set aside.
- A daily tick (`POST /api/collect/tick`) asks due questions; `POST /api/collect/provision` sets up the tick and the answer subscription.
- Your timezone is saved from the browser, so periods and question due times are local.
- Deleting a goal or metric also removes its open questions.

## 0.5.0

- Today page: every metric that still needs a value for its current day, week or month, grouped by goal, with one-tap entry. It uses your local date.
- Adjustments now show on the charts as labelled markers, and each metric compares before and after: the weekly rate of change for numbers and scales, the share of Yes answers for habits.
- Progress reloads when you add or delete an adjustment.
- Metrics remember the date of their latest value (`lastObservedAt`, replacing `lastCollectedAt`). Metrics recorded before this release show as due until their next value.

## 0.4.0

- Progress: each goal shows its status (ahead, on track, at risk, behind, no data), outcome and effort meters with a marker for where the plan says it should be, and how much of its time has passed. The tree shows each sub-goal's progress.
- Metrics show their score, status and trend: a projection to the end date and when the target will be reached for numbers and scales, adherence and streaks for yes/no habits.
- Charts for every metric type except text: values with the plan, target and trend lines, a rolling adherence line for yes/no habits, and answers on a worst-to-best axis for choices.
- New route `GET /api/goal/{id}/progress` computes progress for a goal's whole subtree.
- Local `gradle run` rebuilds the UI when its source changes.

## 0.3.0

- Goals UI: a goal list, a goal page with a collapsible tree of sub-goals, editing, status changes (complete, abandon, reopen) and delete.
- Metrics UI: add and edit metrics of all five types, and record values with a control for each type (number, Yes/No, scale points, choices, text), with an optional date and note.
- Adjustments UI: log behavior changes on a goal and link them to metrics.
- The goal tree response always includes its metrics and children lists, even when they're empty.

## 0.2.0

- Goal trees: create root goals, add sub-goals and steps, and load a whole subtree with its metrics.
- Metrics of five types (numeric, yes/no, scale, choice, text) with manual observations, plus adjustments that record behavior changes.
- Every goal, metric, observation and adjustment is private to its owner; other users' ids return 404.
- Design doc in docs/design.md.

## 0.1.0

Initial release