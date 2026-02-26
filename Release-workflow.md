# Release Workflow

Step-by-step checklist for deploying an amendment release, from initial
proposal through to the published bylaws on the website.

---

## Prerequisites

- Push access to the repository
- Node.js installed, with `npm install` completed in the repo root
- Git configured for commits and tagging
- Membership in `@CatholicOS/board` (required for BYLAWS.md approval)

---

## Phase 1 — Propose the amendment

1. **Create an amendment branch** from `main`:

   ```sh
   git checkout main && git pull
   git checkout -b amendment/YYYY-NN-short-title
   ```

   The branch name **must** match the pattern `amendment/YYYY-NN-short-title`
   (e.g. `amendment/2026-02-quorum-threshold`). CI will reject any other
   pattern when `BYLAWS.md` is modified.

2. **Edit `BYLAWS.md`** with the proposed changes.
   - Increment the `Version:` MINOR number (e.g. `1.0` → `1.1`).
   - Do **not** update the `Last Amended:` date yet — the tagging script
     handles that automatically.
   - Optionally update `CHANGELOG.md`.

3. **Do not modify any other files** in the amendment branch. CI enforces
   that only `BYLAWS.md` and `CHANGELOG.md` are changed.

4. **Commit and push** the branch:

   ```sh
   git add BYLAWS.md
   git commit -m "Amendment YYYY-NN: short description"
   git push -u origin amendment/YYYY-NN-short-title
   ```

---

## Phase 2 — Open and review the Pull Request

5. **Open a Pull Request** against `main`. The PR template will load
   automatically — fill in every section:
   - Amendment ID and proposed version increment
   - Summary of changes (articles/sections affected)
   - Rationale
   - Approval authority (Board resolution, members' vote, etc.)

6. **CI checks run automatically** on the PR:
   - **Markdown Lint** — validates formatting of all `.md` files.
   - **Governance Enforcement** — verifies the amendment branch name.
   - **Bylaws Approval Check** — requires at least **3 approvals** from
     `@CatholicOS/board` members before the PR can merge.

7. **Obtain formal approval** outside of GitHub (Board resolution, members'
   vote, etc.) as required by the bylaws. Record the resolution number or
   date in the PR's "Approval record" section.

8. **Collect the required reviews** on the PR (minimum 3 approvals).

---

## Phase 3 — Merge

9. **Merge the PR** into `main` using a **merge commit** (not squash, not
   rebase). History rewriting is prohibited on amendment branches.

   After merge, `main` reflects the newly effective bylaws.

---

## Phase 4 — Tag and deploy

10. **Pull the updated `main` branch**:

    ```sh
    git checkout main && git pull
    ```

11. **Create the version tag** using the npm helper:

    ```sh
    npm run tag -- v1.1
    ```

    This command:
    - Validates the `vMAJOR.MINOR` tag format
    - Updates the `Last Amended:` date in `BYLAWS.md` to today
    - Commits the date change
    - Creates the git tag

12. **Push the tag**:

    ```sh
    git push origin main --tags
    ```

13. **CI validates the tag** automatically:
    - Tag name matches `vMAJOR.MINOR` format
    - Tag name matches the `Version:` declared in `BYLAWS.md`
    - `Last Amended:` date matches the tagged commit's date

14. **Deployment triggers automatically** — once governance enforcement
    passes on the tag push, the **Deploy Bylaws to WordPress** workflow:
    - Converts `BYLAWS.md` to HTML via Pandoc
    - Publishes or updates the bylaws page on the WordPress site

---

## Quick-reference checklist

```text
[ ] Branch created: amendment/YYYY-NN-short-title
[ ] BYLAWS.md edited with version incremented
[ ] PR opened using the amendment template
[ ] CI checks passing (lint, branch name, approval count)
[ ] Formal approval obtained and recorded in PR
[ ] 3+ board approvals on the PR
[ ] PR merged to main (merge commit, no squash/rebase)
[ ] npm run tag -- vX.Y executed on main
[ ] Tag pushed to origin
[ ] CI tag validation passing
[ ] WordPress deployment confirmed
```

---

## Troubleshooting

### CI fails with "Last Amended date does not match tagged commit date"

The tag was created without using the `npm run tag` script, so the date in
`BYLAWS.md` is stale. Delete the tag, run `npm run tag -- vX.Y`, and push
again:

```sh
git tag -d vX.Y
git push origin :refs/tags/vX.Y
npm run tag -- vX.Y
git push origin main --tags
```

### CI fails with "Tag does not match BYLAWS.md version"

The `Version:` field in `BYLAWS.md` was not incremented to match the tag.
Go back and amend the version in a new commit before tagging.

### Bylaws Approval Check fails

The PR needs at least 3 approvals from `@CatholicOS/board` members.
Request additional reviews before merging.
