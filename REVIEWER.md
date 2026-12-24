# Review guide: .github

## What this is
The public defaults repository of the NETIX-AI organization: the pull request template, the issue forms and the organization's profile page. Nothing is built or deployed. A merge takes effect at once in every repository of the organization that has no template of its own.
A mistake here shows internal detail to the public, or breaks issue creation in many repositories at the same time.

## Map
- `.github/pull_request_template.md` default pull request body
- `.github/ISSUE_TEMPLATE/` default issue forms and `config.yml`
- `profile/README.md` the organization's page on GitHub; `README.md` describes this repository
- Generated or vendored: none

## Invariants
- INV-1 Nothing here names a customer, a host, an internal process or a private repository beyond what the profile page already links, and no credential appears. Why: this repository is public, and its text is shown in every repository of the organization. Check: read every added line as an outsider would.
- INV-2 Wording in `.github/` stays generic enough for every repository: no language, framework, service or team is assumed. Why: a template here applies to every repository that lacks its own. Check: added instructions that only some repositories could follow.
- INV-3 `.github/pull_request_template.md` keeps exactly three sections, Summary, Evidence and Merge danger, and the field names Door, Blast radius and Revert cannot restore. Why: agent guides across the organization tell authors to write these sections, so a renamed one no longer matches what they produce. Check: the headings and the three bold labels.
- INV-4 Each file in `.github/ISSUE_TEMPLATE/` other than `config.yml` has `name`, `description` and a `body` with at least one input field, each `id` is unique in its file, and every field has a label. Why: GitHub does not offer a form with invalid syntax, and it would vanish from every repository at once. Check: read the YAML of a changed form in full.
- INV-5 `.github/ISSUE_TEMPLATE/config.yml` keeps `blank_issues_enabled: true`. Why: a report that fits no form must still have a way in. Check: that line.
- INV-6 The profile page stays at `profile/README.md`. Why: GitHub renders that path as the organization's page (`README.md`). Check: a moved or deleted file under `profile/`.

## Quality checks
- Q-1 Template guidance is in HTML comments, one line each, so it does not appear in the finished pull request.
- Q-2 The pull request template stays under 30 lines.
- Q-3 A field is required only when an issue is useless without it. Bug reporters are not asked for a solution.
- Q-4 A new label in a form is one the repositories have; say in the pull request where it was created.
- Q-5 Text uses plain words and explains a term where it first appears.

## Cross-repo contracts
- Every repository in the organization without its own template uses these files. Four repositories ship their own pull request template and are not affected by a change here; two of them also ship their own issue templates.
- The other public organization keeps its own copy of these templates. A change to the three sections or to the form fields belongs in both, except the ticket form's Parent field and the bug form's Source field, which only this copy has.

## Verify
No runnable checks: review by reading. Read a changed form's YAML in full, then its preview on GitHub.

## Do not flag
- Links, badges and repository names already on `profile/README.md`, unless the diff touches them.
- Choices separated by a vertical bar in the pull request template: the author keeps one.
- Issue forms that never mention an internal handbook: deliberate, see INV-1.
