---
trigger: always_on
---

# Completion Gates

An agent tends to feel done before the work is: the code looks right and the tests pass, while the email never leaves, the migration stopped halfway, or a refactor made in passing broke a path that worked. Done is what the evidence shows, not what the code suggests.

## Core behavior first

<!-- rule id=completion-gates/core-verified-before-refactor -->
- Do not refactor, rename, or reformat code beyond what the task needs until the task's core behavior passes its verification.
  - A change in passing alters paths that were correct, and a failure then has two possible causes instead of one.
  - Do a cleanup you notice after the core passes, as its own step, and verify again; when it is out of the task's scope, list it in the report instead.

<!-- rule id=completion-gates/correctness-before-performance-style -->
- Work in this order: functional correctness, then performance, then style.
  - While a functional requirement fails or is unverified, do not spend the task on performance or style.

## What the flow leaves behind

<!-- rule id=completion-gates/check-side-effects -->
- When the flow you verify writes outside its response, check the state it left, not only the response, the screen, or the exit code.
  - Writes are, for example, database rows, files, sent emails or messages, queued jobs, and migrations.
  - Query the rows, open the file, read the development mailbox or the provider's sandbox log, and inspect the job queue.
  - A migration counts only when it applied completely: check that the schema has what the code reads, following `database.md` for where it may run.
  - A `200` response or a success message proves the handler answered, not that the write happened.

<!-- rule id=completion-gates/release-verification-resources -->
- After verifying, release what you started for the verification.
  - Stop the processes, servers, and containers you started, and delete the temporary files and the test data you created.
  - Report what you leave running on purpose and how to stop it.

## Look for failures

<!-- rule id=completion-gates/look-for-failures -->
- Verify to find what fails, not to confirm what you built: your own judgment of your work is generous.
  - Besides the case you built for, run the inputs the change is most likely to get wrong: empty or invalid input, a missing configuration value, a dependency that fails.
  - For a change that crosses components, `end-to-end-verification.md` says which failure its end-to-end run covers.
