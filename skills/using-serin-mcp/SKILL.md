---
name: using-serin-mcp
description: Start here for Serin - authentication, the rules every tool follows, and which module skill (jobs, applications, evaluations, candidate outreach, web search, candidate job search) to read before using a tool
---

# Using Serin

Serin exposes tools for two kinds of Serin account. **Recruiters** get
org-side recruiting tools: job posting management, applicant review, interview
analysis, and the application pipeline. **Candidates** get job-seeker tools,
starting with searching Serin's public job board (see "Candidate accounts"
below). Each account sees only its own role's tools. Every recruiter tool call
is scoped to the caller's own organization - there is no way to read or write
another org's data. The one deliberate exception is
candidate sourcing (`search_serin_candidates`, `read_candidate_resumes`): it
finds candidates on Serin who agreed to be found (plus your own organization's
past applicants), and says only that someone applied to a similar role
elsewhere, never which company or job.

This is the entry point. The tools are documented in module skills; **read the
module for the job at hand before calling its tools** (they are separate
resources so you only load what you need):

| Module | Read it for | Tools |
|---|---|---|
| `../using-serin-mcp/SKILL.md` (this guide) | Reading any of these guides as a tool call, for clients that can't read resources | `get_serin_skill` |
| `../serin-jobs/SKILL.md` | Posting, editing and removing jobs; generating interview objectives; pre-application screening questions and the job's phone-call settings; the organization profile | `get_organization_details`, `update_organization_details`, `search_locations`, `list_organization_jobs`, `get_job_details`, `create_job`, `update_job`, `delete_job` |
| `../serin-applications/SKILL.md` | Reviewing applicants, changing status/labels/deadlines, acting on many at once, managing the organization's application labels | `list_job_applications`, `get_application_detail`, `compare_candidates`, `update_application`, `bulk_update_application_status`, `bulk_update_application_labels`, `bulk_update_application_deadline`, `list_organization_labels`, `update_organization_labels`, `delete_organization_labels` |
| `../serin-evaluations/SKILL.md` | What a score, band and integrity tier mean; interview reports, recordings, job analysis | `get_interview_session`, `get_interview_recording`, `get_job_analysis` |
| `../serin-candidate-sourcing/SKILL.md` | Finding new candidates for a job, among Serin's own candidates (profiles, applicants to similar jobs, their resumes) and on public profiles, each with an email, then asking the recruiter whom to invite | `search_serin_candidates`, `read_candidate_resumes` (also uses `get_job_details`, `get_organization_details`, `list_job_applications`, `invite_candidate`, and `exa_search` when the client has no web search of its own) |
| `../serin-candidate-outreach/SKILL.md` | Inviting and emailing candidates, redo invitations, meetings with candidates, sourced prospects, automated prescreen and interview reminder phone calls | `invite_candidate`, `send_application_email`, `redo_interview`, `schedule_meeting`, `request_resume_upload` (upload card, link only as fallback), `upload_resume_file` (called by the upload card only), `add_prospect`, `screen_prospect_resume`, `invite_prospect`, `get_candidate_phone_calls`, `schedule_candidate_phone_call`, `set_candidate_call_phone` |
| `../serin-web-search/SKILL.md` | Searching the live web (companies, people, news, documentation) with page text, highlights or summaries; available to every role | `exa_search` |
| `../serin-candidate-jobs/SKILL.md` | **Candidate accounts:** searching Serin's job board for open jobs, reading a job's full posting and answering questions about it, applying to one (resume, screening questions, interview link), and managing the resumes on their profile | `search_jobs`, `get_job_posting`, `apply_to_job`, `request_application_resume_upload` (upload card, link only as fallback), `upload_application_resume` (called by the upload card only), `list_my_resumes`, `add_profile_resume`, `request_profile_resume_upload`, `remove_profile_resume`, `set_primary_resume` |

**Can't read MCP resources?** Many chat clients (ChatGPT, claude.ai connectors) give
you tools only, and these guides are not among your installed skills there. Read
any of them with the Serin tool instead:

- **`get_serin_skill(name)`** - returns the text of one guide: `using-serin-mcp`
  (this one), `serin-jobs`, `serin-applications`, `serin-evaluations`,
  `serin-candidate-outreach`, `serin-candidate-sourcing`, `serin-web-search` or
  `serin-candidate-jobs`. Read-only; available to recruiters and candidates. When the
  user asks to use a Serin skill, or to source or find candidates, call it with
  that guide's name and follow what it says, rather than saying the skill is missing.

Which flows span modules:

- *Review applicants and decide:* jobs (find the job) -> applications (list,
  detail, update) -> evaluations (the reasoning behind a score) -> outreach (tell
  the candidate).
- *Create a job and invite people:* jobs -> outreach.
- *Find new candidates for a job:* jobs (get the job) -> sourcing (Serin's own candidates first, then the web; one merged shortlist) -> outreach (invite the ones the recruiter picks).

## Authentication

This server requires Supabase OAuth. Connect with `auth="oauth"` (or your
client's equivalent) — the first connection opens a browser to Supabase login,
then a consent screen on the Serin website.

- **Candidate accounts** see a plain consent screen (client name, redirect
  target) with no organization to pick: candidate tools act on the candidate's
  own account only.
- **Recruiter accounts** additionally pick which organization the connection
  acts on, if they belong to more than one. That choice is fixed for the life
  of the connection — there is no way to switch orgs mid-session; disconnect
  and reconnect (repeating consent) to pick a different org.

Which tools a connection gets depends on the account that signed in:

- **Recruiter accounts:** every tool above except `search_jobs`.
- **Candidate accounts:** `search_jobs`, `get_serin_skill` and `exa_search`.
- Accounts that haven't finished onboarding can't complete the consent screen.

`exa_search` is the only tool every signed-in account gets. Tools for another
role are hidden from `list_tools()`, and calling one directly by name returns a
`ToolError` ("requires the recruiter role" / "requires a candidate account").

## Candidate accounts

A candidate's connection acts for the candidate themself: there is no
organization, and the recruiter rules below (previews before emailing, labels,
invites) don't apply to them. A candidate can search the job board
(`search_jobs`), read a job's full posting to answer their questions about it
(`get_job_posting`), apply to a job (`apply_to_job`: preview, then `confirm=true`;
they choose the resume and answer the screening questions themselves - never
answer for them) and manage the resumes on their profile (`list_my_resumes`,
`add_profile_resume`, `remove_profile_resume` - preview, then `confirm=true` -
and `set_primary_resume`), all in `../serin-candidate-jobs/SKILL.md`, and search
the web (`exa_search`). The interview itself runs in their browser from the
link `apply_to_job` returns. Talk to a candidate as a job seeker, not as a
recruiter.

## Never show raw IDs to the end user

Every tool result includes UUIDs — `job_id`, `application_id`,
`candidate_user_id`/`user_id`, `organization_id`, `session_id` — purely so you
can chain them into follow-up tool calls (e.g. take a `job_id` from
`list_organization_jobs` and pass it to `list_job_applications`). **Never
print these IDs in your response to the end user** — they're internal
plumbing, not information a recruiter finds useful. Refer to rows by their
human-meaningful fields instead: job title, candidate name/email, application
status, dates, scores, etc. Keep the IDs in your own working context only,
for the next tool call.

## Rules every tool follows

- **Two-step actions.** Anything that emails a candidate, deletes data or
  changes many records at once takes `confirm` (default `false`). Without it
  nothing happens and you get a preview. Show the preview to the recruiter and
  only call again with `confirm=true` after an explicit yes. A preview that
  can't show what would happen is a failure, not an empty preview.
- **Results are typed.** A tool returns its result object or an `error` field
  (`ErrorResult`) instead of raising - check for `error` rather than assuming
  success.
- **Don't invent.** Fields an organization or candidate hasn't filled in are
  null; say so rather than guessing.
- **"Add" or "invite" someone means `invite_candidate`.** Then offer, in a
  P.S., to add them as a prospect instead (`add_prospect`: resume on file, no
  email yet). See the candidate outreach module.
- **Ask about labels for every new application.** Before confirming
  `invite_candidate` or `add_prospect`, ask the recruiter whether to add labels
  (from `list_organization_labels`); they may say no (`label_ids=[]`). Labels
  are always catalog `id`s, never free text.
- **Previews are shown once.** Where the client shows Serin's preview card, the
  card is the preview; don't repeat its email in chat.

## Errors that apply everywhere

- `"Not authenticated"` - no valid access token on the call.
- `"Not authorized: recruiter role required"` - caller isn't a recruiter.
- `"Not authorized: candidate account required"` - a candidate tool was called
  by an account that isn't a candidate.
- `"Job not found in your organization"` / `"Application not found in your organization"` /
  `"Interview session not found in your organization"` - the id exists but
  belongs to a different org (or doesn't exist at all).
- `"Your session was not accepted for this action. Please reconnect and try
  again."` - the connection's sign-in needs to be refreshed.
- `"This action is not available right now. Please try again shortly."` and the
  tool-specific `"... could not be sent / created / deleted right now. Nothing
  was ..."` - the request was refused or never went out (also what a *preview*
  returns when it fails); nothing was changed, so trying again is safe once the
  recruiter has reconfirmed.
- `"The result of ... could not be confirmed - it may or may not ..."` - from a
  `confirm=true` call when no answer came back (a timeout, a dropped connection,
  a server error). **The action may have happened, so do not just call again**:
  that can email a candidate twice. Tell the recruiter the outcome is uncertain
  and settle it first where you can - each module says how (`delete_job`: check
  `list_organization_jobs`; invites and prospects: check the application; a
  `bulk_update_*` is safe to repeat). An email with nothing to look up is the
  recruiter's decision to resend.

Module-specific errors are listed in each module.
