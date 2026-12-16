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
  A docs-only change, such as README wording, needs no review: the agent re-reads its own diff and says so.
- Read the diff before every push for anything about other people, private links or personal details.
  Nothing scans what a cloud session pushes.
- Forge: GitHub; PR means pull request.
- CI: none.
  If GitHub Actions are added to generate profile images, their run result goes in the PR body.
- Commit identity: cloud sessions commit as the container's own identity, which is deliberate (global rules); local sessions use the address agent-config's `git-identities.psd1` gives for GitHub.
- Branch clean-up: agents delete branches proven merged, one delete per call, each reported.
  Amelia, 2026-12-16: "Agents clean up".
  A cloud session's proxy refuses branch deletes, so there they are listed for Amelia instead.
- Still Amelia's at every level: deleting a branch or tag holding work found nowhere else, force-pushing, rewriting history, repository settings.
- Forge settings checked 2026-12-16 by the GitHub API: public; no rulesets; `main` not protected; `allow_auto_merge` false; `delete_branch_on_merge` false.
  So nothing on GitHub stops a direct push to `main` or a force-push: the rules above rest on this file alone until Amelia adds a ruleset like the website repository's.

## Attribution

Same as the website repository (Amelia, 2026-12-16: "Same as the site").
End commit messages with a `Co-Authored-By: Claude <model name> <noreply@anthropic.com>` trailer naming the model writing that commit, taken from the harness's current attribution line, never copied from an earlier commit or from this file, and keep the harness's `Claude-Session` line.
Pull request descriptions and comments an agent posts carry the harness's generated-with footer, with a `Model: Claude <model name>` line of its own just above it.
A commit or PR carrying more than one model's work names each.

## House style

- Never write an em dash (U+2014).
- Markdown prose goes one sentence per line.
