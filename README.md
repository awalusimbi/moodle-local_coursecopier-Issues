# moodle-local_coursecopier

**Course Copier** (`local_coursecopier`) is a Moodle admin tool that duplicates a whole
course category — including every subcategory and course inside it — into an empty
destination category. The copy runs in the background as an adhoc task, so you can queue
it (or schedule it for later) and walk away; a **live progress view** tracks it on the page
and an email is sent when it finishes.


> **Course Copier** in v2.0.

## Features

- **Scales to huge sites.** Source and destination are chosen through **AJAX autocomplete
  fields** that search categories by name or ID on demand. The full category tree is never
  loaded into the page or the form, which removes the memory crashes the old dropdown-based
  form caused on sites with very large numbers of categories.
- **Live preview.** As you pick categories, a "duplication flow" panel shows the origin's
  course/subcategory counts, whether the destination is empty, and whether the selection is
  valid — fetched asynchronously through a web service.
- **Live progress tracking.** Every duplication is recorded as a *job*. The page shows a
  progress bar that polls the server and advances as courses and subcategories are copied
  ("3 / 89 courses…"), through to *completed*, *failed* or *stopped*. The **last duplication**
  is shown on the main page, and a **full report** (*View all duplications*) lists the whole
  history — both with the same live bars.
- **Run now or schedule.** Choose **Run now** (queued for the next cron run) or **Schedule
  for a specific time** with a date/time picker. A **Run cron now** button processes pending
  background tasks on demand so you don't have to wait for the cron cycle.
- **Keep teachers (optional).** Tick *Keep teachers enrolled* to re-create only the
  **teacher** enrolments (`editingteacher` / `teacher`) on the copied courses. Students are
  never copied, and no student data is brought across.
- **Hides the origin on success.** When a duplication completes fully, the origin category is
  hidden automatically so the new copy becomes the live one. (It is left visible if the copy
  failed or was only partial.)
- **Safe by default.** A confirmation modal summarises what will be copied. Server-side
  validation guarantees both category IDs exist and that the destination is completely empty,
  and access is gated by a dedicated capability.
- **Theme-aware, modern UI.** Hero header, numbered stepper, cards, badges and pill buttons
  that inherit the active theme's colours, corners and elevation via Bootstrap `--bs-*`
  variables, with automatic **dark mode** and **RTL** support (ships with English and Hebrew).
- **Resilient background processing.** Duplication runs as an adhoc task. User data
  (enrolments, role assignments, completion, logs, grades, groups) is excluded from the copy;
  course content, activities, blocks and filters are kept. A failure on one course is logged
  and skipped rather than aborting the whole run, and interrupted jobs are auto-marked failed.
- **Operational guardrails.** A dedicated capability, per-user rate limiting, structured
  logging, short-lived application caching of category/course lookups, and a full Privacy API
  implementation for the stored job records.

## Requirements

- **Moodle 4.3 or later.** The plugin uses the modern `core_external` web service API
  (4.2+) and the `core/modal_save_cancel` JS module (4.3+).
- **Cron must be running.** Duplications execute as background (adhoc) tasks, so a working
  Moodle cron is required. Frequent cron (e.g. every minute) makes "Run now" feel immediate.
- Full theme tinting of the status colours requires a Bootstrap 5 theme (Moodle 4.4+);
  on earlier Boost it falls back to neutral defaults and still looks clean.

## Capability

`local/coursecopier:duplicate` — required to open the tool, run a duplication, and use the
autocomplete/preview/progress web services. By default **no role** is granted it, so out of
the box only **site administrators** (who bypass capability checks) can use the tool. Grant it
to a custom role if you want to delegate access.

## Install

1. Copy this plugin into your Moodle as `local/coursecopier`:
   ```
  
  
2. The directory name **must** be `coursecopier` to match the component `local_coursecopier`.
3. Visit *Site administration → Notifications* and complete the upgrade. This installs the
   `local_coursecopier_jobs` table and the capability.
4. **Purge all caches** (*Site administration → Development → Purge caches*) so the template,
   CSS, JavaScript and language strings are served.

## How to use

1. Go to *Site administration → Courses → Course Copier*.
2. **Origin** — type a category name or ID and pick the category to copy *from*.
3. **Destination** — type and pick an **empty** category to copy *into*. (Create one first
   if none exist; the page warns you when there are no empty categories.)
4. Optionally adjust the shortname extensions: the *new* extension is appended to copied
   course shortnames, and any *old* extension found is replaced by the new one — e.g. courses
   
5. Choose **Teacher enrolments** — leave unticked for clean, empty copies, or tick to keep the
   teachers enrolled.
6. Choose **when to run** — *Run now* (next cron run) or *Schedule for a specific time*.
7. Submit and confirm in the dialog. Watch the **progress bar** on the page, and/or wait for
   the completion email. Use **Run cron now** if you want to kick the queue immediately, and
   **View all duplications** to see the full history.

### Running it immediately

"Run now" queues the job for the next cron run. To start it right away:

- Click **Run cron now** on the page (processes Moodle's due background tasks), or
- On the server CLI:
  ```
  php admin/cli/adhoc_task.php --execute
  ```

A scheduled job starts at the first cron run at or after its chosen time.

## Privacy

The plugin stores a record per duplication request in `local_coursecopier_jobs`, keyed to the
requesting user (`userid`), with the origin/destination category ids, status, timestamps and
scheduled time. The Privacy API provider (`classes/privacy/provider.php`) declares this table
and implements export and deletion (including the user-list provider), all at the **system**
context. No course content or other users' data is stored by the plugin.


The search web service inspects only the matched categories plus their ancestors' names
(capped at 50 results), so search cost stays bounded regardless of how many categories the
site has. Progress is recorded per copied course/subcategory; the report only polls jobs that
are still in flight.


- Background adhoc-task duplication of a category's courses and subcategories into an empty
  destination, with shortname extension rewriting, rate limiting, logging and caching.


by Walusimbi Allan, Experia Consults.

Enjoy, and please open issues on GitHub for any bug or request.
