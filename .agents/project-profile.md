# Project profile: amelia-m/amelia-m

How agents work in this repository, kept here so it survives sessions.
This is Amelia's GitHub profile repository: GitHub shows its `README.md` on her profile page.
It is public, so every push publishes, and nothing private goes in any file here: no open items, no names of private repositories, no hostnames or internal links (Amelia, 2026-12-16).
Open items for it are kept in `docs/website_todo.md` in the repository her website's content is exported from.

## Review, push and merge

Level 2: push its own branch after a clean local review; every merge still waits for Amelia.
Amelia, 2026-12-16, choosing from the levels offered: "Level 2: push after review".

- Own branch only; never push to `main`.
- Clean local review: the review the `review` skill picks ran (in a cloud session, normally `/code-review`), and every finding is fixed or answered in the pull request body.
  No tests here: review only.
  A change to `README.md` alone needs no review: the agent re-reads its own diff and says so.
  Changes to this profile, `AGENTS.md`, `CLAUDE.md`, `.gitattributes`, `.gitignore` or any workflow file still get the review.
- Read the diff before every push for anything about other people, private links or personal details.
  Nothing scans what a cloud session pushes.
- Forge: GitHub; PR means pull request.
- CI: none.
  The "Profile images" workflow (`.github/workflows/profile-images.yml`) is not CI: it runs daily and on demand, draws the README's images, and commits them to the `output` branch as `github-actions[bot]`.
  `output` holds generated images only; agents never edit or push it, and the ruleset does not cover it.
  A change to the workflow gets the review; it cannot run before merge, since a run from the PR branch would publish to the live `output` branch, so after merging, Amelia runs it once by hand, or an agent does with her go-ahead for that run, and the images are checked.
- Commit identity: cloud sessions commit as the container's own identity, which is deliberate (global rules); local sessions use the address Amelia's global agent rules give for GitHub.
- Branch clean-up: agents delete branches proven merged, one delete per call, each reported.
  Proven merged means every commit on the branch, or its exact change, is in `origin/main`, or its pull request was merged with the branch's tip as head; the branch clean-up script named in Amelia's global agent rules checks exactly that, and anything it cannot prove waits for Amelia.
  A worktree on the branch is removed first with `git worktree remove`, never `--force`.
  Amelia, 2026-12-16: "Agents clean up".
  A cloud session's proxy refuses branch deletes, so there they are listed for Amelia instead.
- Still Amelia's at every level: deleting a branch or tag holding work found nowhere else, force-pushing, rewriting history, repository settings.
- Forge settings checked 2026-12-16 by the GitHub API: public; `allow_auto_merge` false; `delete_branch_on_merge` false.
  Ruleset "protect-main" (id 29661513) is active on the default branch, `main`, with no bypass actors; Amelia, 2026-12-16: "saved the ruleset, check it".
  It blocks deletion of and force-pushes to `main`, and requires a pull request (0 approvals; merge, squash and rebase allowed).
  Nothing on GitHub can enforce the review or the ask-before-merging rule: they rest on this section.

## Attribution

Same as the website repository (Amelia, 2026-12-16: "Same as the site").
End commit messages with a `Co-Authored-By: Claude <model name> <noreply@anthropic.com>` trailer naming the model writing that commit, taken from the harness's current attribution line, never copied from an earlier commit or from this file, and keep the harness's `Claude-Session` line.
Pull request text gets the harness's generated-with footer.
Pull request descriptions and the comments an agent posts on GitHub also name the model, on a line of their own just above that footer: `Model: Claude <model name>`.
A commit or PR carrying more than one model's work names each.

## House style

- Never write an em dash (U+2014).
- Markdown prose goes one sentence per line.
