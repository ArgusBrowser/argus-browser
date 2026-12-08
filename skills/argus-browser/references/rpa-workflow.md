# From one successful run to a scheduled RPA script (MCP)

Once a task works by hand with the page tools, turn it into a script. The script then runs on
the user's machine on a schedule, without a model in the loop.

Each step below is one MCP tool. Do them in order and read each result before the next call: the
host checks every step and will refuse to skip one.

## 1. Learn the SDK you are writing against

`argus_rpa_get_sdk` with no arguments returns the method catalog. Call it again with the exact
`methods` you plan to use to get their contracts and examples. Write only against methods the
catalog lists.

## 2. Agree a plan with the user

`argus_rpa_begin_build` takes a complete structured `plan`: goal, profiles, inputs, output,
acceptance requirements, stop conditions, limits and steps. Follow the schema the tool exposes
exactly. It returns a readable projection and a plan hash.

**Show the projection to the user and wait for their yes.** The plan is what they are approving;
do not lower its acceptance requirements later to make a failing test pass.

## 3. Validate, then test offline

- `argus_rpa_validate_script` with the script `body`. Fix every issue it reports. A pass returns
  a `validation_receipt` for the exact bytes.
- `argus_rpa_contract_test` runs the script in a sandbox against an in-memory suite. Nothing
  touches a real browser, network or account. Pick the `suite` that matches the site and workflow.

## 4. Save and verify

- `argus_rpa_save_draft` with `build_session_id`, `plan_hash`, `plan_confirmed: true` and the
  `validation_receipt`. Omit `script_id` to create a script; pass it to add a new version.
- `argus_rpa_prepare_script` marks the draft Verified. It still cannot run in production.

## 5. Test on one real profile

`argus_rpa_test_run` with `mode: "inspection"` first. Inspection blocks every declared write, so
it is safe on a real account. Use `mode: "canary"` for a minimal real run only after the user
agrees. For a script that only reads, `argus_rpa_test_readonly_canary` runs a bounded sample.

Then:

- `argus_rpa_wait_run` until the run reaches a final status. A task id is not proof of success.
- `argus_rpa_inspect_output` to look at the records it actually wrote.
- If it failed: `argus_rpa_diagnose_run`, fix the script, validate again, test again. The host
  blocks re-running the same failed source, so change the script, not the test.

## 6. Publish, run, schedule

- `argus_rpa_publish_script` activates a Verified version. It needs `confirm: true` and the
  user's go-ahead.
- `argus_rpa_prepare_run` resolves the exact version, profiles, parameters and output, and
  returns a short-lived `confirmation_token`. Show its summary to the user.
- `argus_rpa_run_script` with that token and `confirm: true`.
- `argus_rpa_schedule_script` for a recurring or one-time schedule. Times are UTC.
- `argus_rpa_acceptance_check` is the final host check: active version, a successful test run,
  an enabled schedule and the output all line up.

Manage schedules with `argus_rpa_list_schedules`, `argus_rpa_update_schedule`,
`argus_rpa_disable_schedule` and `argus_rpa_delete_schedule`.

## Where results go

`argus_rpa_list_output_destinations` lists the destinations on this machine as opaque refs.
Create one with `argus_rpa_create_output_destination` (`confirm: true` after the user agrees):

- `kind: "local"` writes files (`jsonl`, `csv`, `sqlite` or `xlsx`).
- `kind: "webhook"` posts to an HTTPS URL.
- `kind: "google_sheets"` creates a new spreadsheet. It opens the Google consent in the user's
  browser and returns `status: "pending"` with a `job_id` instead of a ref. Ask the user to
  finish the consent, then call `argus_rpa_list_output_destinations` and read
  `googleSheetsConnection`: `completed` carries the new `ref`, `failed` carries an `errorCode`.
  You never see the Google tokens.

## Writes on Facebook and Instagram need a person

A script that posts, comments, messages, joins or invites first produces an exact preview. A
person must approve that preview in the Argus desktop app before the write can happen.

- Nothing you pass counts as approval: not `confirm`, not a token, not `riskAccepted`.
- You can only watch: `argus_rpa_list_write_approvals` lists what is waiting, and
  `argus_rpa_get_write_approval` reads one result (approved, rejected, expired or consumed).
- When approvals are waiting, tell the user to review them in the desktop app. If one is
  rejected, stop that write and report it. Do not generate a new preview to try again unless the
  user asks.

## When a scheduled run breaks later

`argus_rpa_list_runs` and `argus_rpa_get_run` show what happened. `argus_rpa_get_run_timeline`
gives the ordered steps and evidence, and `argus_rpa_diagnose_run` says what kind of fault it was
and whether a retry is safe.

- Login expired, captcha or checkpoint: this needs the user. Report it; do not retry.
- A selector no longer matches: fix the script, then go back to step 3.
- `argus_rpa_retry_run` only when the diagnosis says the retry is safe and no effect had started.
- `argus_rpa_cancel_run` stops one queued or running task.
