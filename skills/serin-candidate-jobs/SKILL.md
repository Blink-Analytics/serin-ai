---
name: serin-candidate-jobs
description: "Serin candidate jobs module: for candidate accounts - search Serin's public job board for open jobs by title, work mode, contract, schedule, experience and field, read a job's full posting and answer questions about it, apply to one from the chat (resume, screening questions, interview link), and manage the resumes on their profile (list, add, remove, set primary)"
---

# Serin: job search, job postings, applying and profile resumes, for candidates

Part of the Serin skills - start from `../using-serin-mcp/SKILL.md` for authentication and the rules every
tool follows. This module is for **candidate accounts** (job seekers). Recruiters don't get these tools; their job
tools are in `../serin-jobs/SKILL.md`.

## `search_jobs`

- **`search_jobs(query=None, work_mode=None, employment_type=None, schedule=None, experience_level=None, domain=None, posted_within_days=None, hide_applied=False, limit=10, offset=0)`**
  - searches the same open jobs as the Jobs page on the Serin website, newest first: public postings that are
    published, still taking applications, and whose deadline hasn't passed. Read-only.
  - `query` matches **the job title only** (at least 2 characters). Put the role in it ("data analyst",
    "designer") and express everything else with filters. A shorter query is ignored and a `notes` entry says so.
  - Filters (each a list; a job matches a filter if it matches *any* of its values, and must match *every*
    filter given):
    - `work_mode`: `Remote`, `Hybrid`, `Onsite`
    - `employment_type`: `Employee`, `Contractor`, `Intern`
    - `schedule`: `Full-time`, `Part-time`
    - `experience_level`: `Entry` (0-2 years), `Mid` (3-5), `Senior` (6-9), `Lead` (10+)
    - `domain`: the website's job fields - `Engineering`, `Software Development`, `Data Science & Analytics`,
      `Product Management`, `Design & UX`, `Marketing`, `Sales`, `Finance & Accounting`, `Human Resources`,
      `Operations`, `Customer Success`, `Legal`, `Healthcare`, `Education`, `Manufacturing`, `Consulting`,
      `Research & Development`, `IT & Infrastructure`, `Cybersecurity`, `Quality Assurance`,
      `Business Development`, `Supply Chain & Logistics`, `Administrative`
    - `posted_within_days`: 1-365
    - `hide_applied=true` leaves out jobs the candidate has already applied to.
  - There is no salary or city filter (the website has none either). To narrow by city or pay, search, then read
    `location` and `salary` on the results and say which ones fit.
  - Paging: `limit` 1-25 (default 10). While `has_more` is true, call again with `offset` = `offset + limit`.
  - Returns `jobs` plus `total` (all matching jobs), `offset`, `has_more` and `notes`. Each job has `title`,
    `company`, `work_mode`, `location` (`Remote`, `Hybrid | City` or `City, Country`), `location_requirement`
    (remote jobs: where applicants must be), `salary` (e.g. `$90K - $120K /yr`, null when the posting lists no
    pay), `employment_type`, `schedule`, `experience_level`, `experience_years`, `domains`, `skills`, `summary`,
    `interview_minutes` (Serin's AI interview length), `application_deadline` (ISO UTC, null = none),
    `posted_at` and `apply_url`.

## `get_job_posting`

- **`get_job_posting(job_id)`**
  - a job's full posting - what its page on the Serin website shows. Read-only; nothing is sent to the company.
  - Returns the same fields as a `search_jobs` job (with the whole `summary`), plus `key_responsibilities`,
    `day_to_day_duties`, `technical_skills`, `soft_skills`, `experience_description`, `required_qualification`
    (education), `accepts_experience_in_lieu`, `benefits`, `company_summary`, `growth_opportunities`,
    `company_website` and `accepting_applications` (false once closed or past its deadline). It doesn't say
    whether the job has screening questions: those are shown only when applying (`apply_to_job`'s preview).
  - Works for any job the candidate could open on the website: public published jobs, and a private job they
    were invited to. Anything else is `"Job not found"`.

## How to use it

- **Don't over-filter.** Only add filters the candidate asked for or clearly implied ("remote" -> `work_mode`,
  "internship" -> `employment_type=["Intern"]`, "junior" -> `experience_level=["Entry"]`). If a search comes back
  empty, say which filters were used and offer to drop one, rather than silently retrying without them.
- **Present jobs as a short list:** title and company, location, pay if listed, and one line on why it fits,
  each linking to its `apply_url`. Mention a close `application_deadline`. Don't paste whole summaries for
  every job; offer more detail on the ones the candidate picks.
- **Reading a job.** When the candidate wants to know more about a job, or asks a question about one ("is it
  remote?", "what would I do day to day?", "do they need a degree?"), call `get_job_posting` and answer from it.
  Keep to what the posting says: when it doesn't cover something (team size, visa sponsorship, tech stack), say
  the posting doesn't mention it - don't guess, and don't present your own assumptions as the company's. You
  can't ask the company questions on the candidate's behalf. Several jobs: read each one you compare.
- **To apply, use `apply_to_job`** (below) when the candidate asks you to. `apply_url` is the job's page on the
  website, to read it there or to apply in the browser if they prefer.
- **Never show `job_id`.** Keep it only for your own follow-up calls.
- `apply_url` is null only when the server can't build links right now; then name the job and company and tell
  the candidate to find it on the Jobs page of the Serin website.
- `salary`, `company` and other fields are null when the posting doesn't say - report that, don't guess.

## Applying: `apply_to_job`

Tools: `apply_to_job`, `request_application_resume_upload` (upload card, link only as fallback),
`upload_application_resume` (called by the upload card only - never call it yourself).

- **`apply_to_job(job_id, profile_resume_url=None, resume_upload_id=None, resume_file_base64=None, resume_file_name=None, answers=None, confirm=False)`**
  - Applies exactly like the website's Apply button: same eligibility checks, screening, resume scoring and
    notice to the company. Always two calls.
  - **Without `confirm`** (nothing is sent) it returns `job_title`, `company`, `interview_minutes`,
    `can_apply` (+ `reason` when not), `already_applied`, `questions` (`id`, `question`, `type`:
    `yes_no` / `numeric` / `text`), `profile_resumes` (`file_name`, `uploaded_at`, and `resume_url` to pass
    back), `resume` (the one you sent, checked), `answers_error` (when you sent answers that don't fit) and
    `notes` (what to ask next). Sending a resume or answers on a preview checks them without applying.
  - **With `confirm=true`** it needs one resume and, when the job has questions, an answer to every one.
    Returns `status` (`applied`, or `rejected` when the screening answers miss the job's requirements on a
    public job - the website does the same), `screening_failed` / `screening_failure_reason`, `resume`,
    `saved_to_profile`, `interview` and a `message`.
  - `interview`: `can_start`, `eligible`, `application_status`, `blocked_reason` and `interview_url` (only when
    `can_start` is true).

- **`request_application_resume_upload(job_id, use_link=False)`**
  - lets the candidate upload a new resume (PDF or DOCX, up to 10 MB) when you can't read the file yourself.
    Where the client shows Serin cards it shows an upload card (no link); otherwise, or with `use_link=true`
    (only when the card doesn't appear or fails), a one-time link. The result text holds the upload id for
    `apply_to_job(resume_upload_id=...)` - never show it. Works once, about 15 minutes, this job only.
- **`upload_application_resume(upload_id, files)`**
  - called by the upload card itself with the dropped file; never call it. Its errors appear on the card:
    `"This upload card has expired or belongs to someone else. Ask your assistant for a new one."` (start a new
    upload) and `"A resume was already uploaded with this card."`.

### The flow

1. The candidate picks a job (from `search_jobs`) and says they want to apply. Call `apply_to_job(job_id)`.
   - `already_applied`: don't apply again; tell them where it stands (`interview`). A candidate the company
     invited who hasn't sent a resume yet gets a `blocked_reason` saying so: give them `job_url` to finish there.
   - `can_apply` false: tell them `reason` (closed, deadline passed, ...). Stop.
2. **Resume.** List their `profile_resumes` by file name and ask which one, or whether to use a new file.
   - A profile resume: pass its `resume_url` as `profile_resume_url`.
   - A new file - in this order: (1) you can read the file on your machine (a CLI): send it as
     `resume_file_base64` (`base64 -w0 cv.pdf`) + `resume_file_name` - never type file contents out; (2)
     otherwise call `request_application_resume_upload(job_id)`: where the client shows Serin cards it shows an
     **upload card** - tell them to drop the file in it and wait until it says it's uploaded (no link to show);
     then pass `resume_upload_id`; (3) only without cards (or `use_link=true` when the card fails) it returns a
     one-time link to show once. A file attached to the chat can't be forwarded - use the upload.
   - A new file is saved to their profile once the application goes in. A profile holds at most
     `profile_resume_limit` (3) resumes, like on the website: when it is full (`can_upload_resume` false) a new
     file is refused - ask which saved one to use, or offer to remove one (`remove_profile_resume`, see
     "Managing resumes") and then upload.
     PDF or DOCX, up to 10 MB, with readable text (a scanned image is refused).
3. **Screening questions.** Ask each `question` in order, in your own short words, and wait for the answer.
   **Never answer for the candidate, guess, or hint at what the company wants** - their answers decide whether
   the application goes through. Send them as `answers`, keyed by `id`: `yes_no` -> true/false, `numeric` -> a
   number, `text` -> their words (up to 1000 characters).
4. **Confirm.** Show what will be sent (job, company, resume file name, their answers) and get a clear yes.
   Then call again with the same resume and `answers` and `confirm=true`.
5. **After applying.** `can_start`: give `interview_url` - the interview runs in the browser on a computer with
   a camera and microphone (not a phone), with Serin's AI interviewer, about `interview_minutes` long. Not
   `can_start`: tell them `blocked_reason`. `status: rejected`: say kindly that this job's requirements weren't
   met; offer to look for other jobs.

- Never show `job_id`, `resume_url` or upload ids - they are internal. Give `interview_url` as a link for the
  candidate to open.
- The upload works once, for about 15 minutes, and only for this job; each `request_application_resume_upload`
  call starts a new one. A failed confirm keeps it, so you can retry.

## Managing resumes

The website's profile page keeps up to 3 resumes; the first is the **primary** (marked Primary there). These
tools do what that page does. Refer to resumes by `file_name`; `resume_url` is internal.

- **`list_my_resumes()`**
  - the profile's resumes, primary first: `resumes` (`file_name`, `uploaded_at`, `is_primary`, `resume_url`),
    `limit` (3) and `can_add` (false when full).
- **`add_profile_resume(resume_upload_id=None, resume_file_base64=None, resume_file_name=None)`**
  - adds a new file (PDF or DOCX, up to 10 MB, readable text). It goes first and becomes the **primary**, like an
    upload on the website. Exactly one source: the file's bytes if you can read it, else an upload id from
    `request_profile_resume_upload`. Refused when the profile is full. Returns the updated list.
  - To apply with a new file, use `apply_to_job` instead - it saves the file to the profile itself.
- **`request_profile_resume_upload(use_link=False)`**
  - like `request_application_resume_upload`, for the profile: an upload card where the client shows cards
    (the same card-only `upload_application_resume` takes the file), else a one-time link. Then call
    `add_profile_resume(resume_upload_id=...)`. Refused when the profile is full.
- **`remove_profile_resume(resume_url, confirm=False)`**
  - removes a resume **and deletes its file**, like Delete on the website. Without `confirm` nothing changes:
    you get `resume`, `is_primary`, `next_primary` (the file name that becomes primary) and
    `applications_using_it` - how many of their applications were sent with it; recruiters can no longer open
    that file once it is gone. Tell them that, get a clear yes, then call with `confirm=true`.
- **`set_primary_resume(resume_url)`**
  - makes that resume the primary (moves it first), like "Set primary" on the website.

### Profile full - making room for a new resume

1. `list_my_resumes` (or the apply preview's `profile_resumes`): show the file names and ask which one to remove.
2. `remove_profile_resume(resume_url)` - tell them what the preview says (primary, applications using it) and
   ask them to confirm; then `remove_profile_resume(resume_url, confirm=true)`.
3. Add the new file: `apply_to_job` with it when they are applying, otherwise `add_profile_resume`.
4. A new file becomes the primary. If they want another one as primary, `set_primary_resume`.

Never remove a resume the candidate didn't pick, and never more than one per confirmation.

## Errors

- `"Not authorized: candidate account required"` - the connection isn't signed in as a candidate (recruiters
  use `list_organization_jobs` for their own jobs).
- `"Jobs could not be searched right now. Try again in a moment."` - the search failed; nothing was changed,
  so retrying is safe.
- `"Finish setting up your Serin profile before applying to jobs"` - the account hasn't finished onboarding;
  send them to the Serin website to complete their profile, then try again.
- `"Job not found"` - the job doesn't exist, is private or isn't published.
- `"The job could not be loaded right now. Try again in a moment."` - `get_job_posting` failed; safe to retry.
- `"You can store up to 3 resumes on your Serin profile. ..."` - the profile is full: apply with one of
  `profile_resumes`, or remove the one the candidate picks (`remove_profile_resume`) first.
- `"Resume not found on your profile"` - `remove_profile_resume` / `set_primary_resume` got a `resume_url` that
  isn't on the profile (or was already removed); call `list_my_resumes` and use one from there.
- `"Only candidate accounts have profile resumes"` - the connection isn't a candidate account.
- `"Your resumes could not be loaded right now. ..."` / `"Your resumes could not be changed right now. Nothing
  was changed ..."` - safe to retry.
- `"The upload could not be confirmed ..."` / `"The removal could not be confirmed ..."` / `"The change could not
  be confirmed ..."` - the outcome is unknown: call `list_my_resumes` and check before doing it again.
- `"Send one resume: ..."` / `"Send the resume: ..."` - `add_profile_resume` needs exactly one of
  `resume_file_base64` or `resume_upload_id`.
- `"Use one resume: ..."` - more than one of `profile_resume_url`, `resume_upload_id`, `resume_file_base64`.
- `"Choose a resume first: ..."` - `confirm=true` without a resume.
- `"That resume is not on your Serin profile"` - `profile_resume_url` isn't one of the preview's
  `profile_resumes`; use one from there.
- `"All screening questions must have valid answers"` / `"Screening answers are required"` - an answer is
  missing or the wrong type (a yes/no needs true/false, a number needs a number).
- `"resume_file_base64 is not valid base64. ..."`, `"The resume file must be a PDF or DOCX"`,
  `"The resume file is larger than 10MB"`, or the website's message about a resume it can't read - fix the file
  or ask for another one.
- `"That upload link was not found, has expired or was issued for another job. Request a new one with
  request_application_resume_upload."` / `"No resume has been uploaded yet. ..."` - start a new upload, or wait
  until the candidate has uploaded. (For the profile the message names `request_profile_resume_upload`; an
  upload made for applying can't be added to the profile, nor the other way round.)
- `"The application could not be sent right now. Nothing was submitted - try again shortly."` - safe to retry.
- `"The result of this application could not be confirmed - ..."` - don't repeat blindly: call `apply_to_job`
  without `confirm`; `already_applied` means it went through.
- A reason such as `"The application deadline for this job has passed."` or `"This job is no longer accepting
  responses"` - the company's rule; tell the candidate.
