---
name: create-github-release
description: "Create a GitHub release for a repo with an auto-generated calver tag and generated release notes. Use when cutting a release."
---

# Create a release for a repo

Create a new GitHub release for a repository with an auto-generated calver tag and release notes. A request to release is the approval: don't ask again before creating it.

**OPTIONAL ARGUMENT:** the repo as `owner/repo`, or just `repo`. If only a repo name (or nothing) is given, the owner defaults to the current repository's owner.

## Instructions

1. **Resolve owner and repo.**
   - `owner/repo` argument: split it.
   - just `repo`: use it with the current owner.
   - nothing: use the current repository.
   ```bash
   gh repo view --json owner,name --jq '.owner.login + "/" + .name'
   ```

2. **Find the default branch:**
   ```bash
   gh repo view $owner/$repo --json defaultBranchRef --jq '.defaultBranchRef.name'
   ```

3. **Get the latest release tag:**
   ```bash
   gh release view --repo $owner/$repo --json tagName --jq '.tagName'
   ```

4. **Check pending commits** (use the default branch from step 2):
   ```bash
   gh api repos/$owner/$repo/compare/$tag...$default_branch --jq '.ahead_by'
   ```
   If 0 commits pending, show a message and stop.

5. **Generate the next calver tag:**
   - Format: `vYYYY.MM.DDx` where x is a letter (a, b, c, ...).
   - Use today's date. If a release with today's date already exists, increment the letter (e.g. `v2026.01.08a` exists -> use `v2026.01.08b`).

6. **Generate the release notes:**
   ```bash
   gh api repos/$owner/$repo/releases/generate-notes \
     -f tag_name="$new_tag" \
     -f target_commitish="$default_branch" \
     -f previous_tag_name="$previous_tag" \
     --jq '.body'
   ```

7. **Create the release:**
   ```bash
   gh release create $new_tag \
     --repo $owner/$repo \
     --title "$new_tag" \
     --notes "$release_notes" \
     --target $default_branch
   ```

8. **Report it**: the link to the new release, the previous tag, the commit count and the release notes.

**IMPORTANT:**
- One repo per run of these steps.
- When releasing several repos at once, wait 15 to 20 seconds between releases. Each release starts a deploy, and deploys started together overload the servers.
