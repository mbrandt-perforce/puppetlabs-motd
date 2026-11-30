# Issue tracker: GitHub

Issues and specs live in GitHub Issues for
`mbrandt-perforce/puppetlabs-motd`. Use the `gh` CLI.

## Conventions

- Create: `gh issue create --title "..." --body "..."`
  Use `--body-file` with a heredoc for multiline bodies.
- Read: `gh issue view <number> --json number,title,body,labels,comments`
- List: `gh issue list --state open`, with appropriate label filters.
- Comment: `gh issue comment <number> --body "..."`
- Labels: `gh issue edit <number> --add-label "..."` or
  `--remove-label "..."`
- Close: post an explanation with `gh issue comment`, then
  `gh issue close <number>`.

Before creating the first issue in a session, verify the target with
`gh repo view --json nameWithOwner`. It must be
`mbrandt-perforce/puppetlabs-motd`; if not, use an explicit `--repo`.
Never file issues into the skills' source repository.

## Parent issues and dependencies

Use native GitHub sub-issues and issue dependencies when supported.
Otherwise, put `Part of #<parent>` and `Blocked by: #<n>, #<n>` at the
top of the child issue body, and list children in the parent's task list.
An issue is unblocked when every blocker is closed.

## Pull requests as a triage surface

**PRs as a request surface: no.**

## Skill operations

- "Publish to the issue tracker" means create a GitHub issue.
- "Fetch the relevant ticket" means read the GitHub issue and comments.

## Wayfinding

- The map is an issue labelled `wayfinder:map`, containing Notes,
  Decisions-so-far, and Fog.
- Link child tickets as sub-issues, or use the parent/task-list fallback.
  Label them `wayfinder:research`, `wayfinder:prototype`,
  `wayfinder:grilling`, or `wayfinder:task`.
- Select the first open child in map order with no assignee and no open
  blockers.
- Claim it with `gh issue edit <number> --add-assignee @me`.
- Resolve it by commenting, closing, and adding a summary and link to
  the map's Decisions-so-far.
