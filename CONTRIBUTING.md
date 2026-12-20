# TIIR GitHub rules

These rules apply in every TIIR repository, to every person and every Claude chat. They follow GitHub flow, the way most software teams work:

- `main` always works.
- Every change is made on its own short-lived branch.
- Every change reaches `main` through a pull request.

## New member: first day

1. Accept the invitation to `TIIR-official`. GitHub sends it by email.
2. Turn on two-factor sign-in for your GitHub account under GitHub, Settings, Password and authentication. The organisation requires it.
3. Install Git and the GitHub CLI (`gh`), then run `gh auth login` and `gh auth setup-git`.
4. Tell Git who you are: `git config --global user.name "Your Name"` and `git config --global user.email "<your GitHub no-reply address>"`. The no-reply address is under GitHub, Settings, Emails.
5. If you use Claude Code, add these lines to `~/.claude/CLAUDE.md` (or ask Claude to add them):

   ```markdown
   # GitHub (TIIR)
   - Every repository in the `TIIR-official` organisation follows TIIR's GitHub rules: https://github.com/TIIR-official/.github/blob/main/CONTRIBUTING.md. Read them before creating a repository, branch, commit or pull request there. Never push to `main`; merge a pull request only when I say so in the chat.
   ```

   Every TIIR repository also has a `CLAUDE.md` pointing to these rules, so Claude follows them in any repository you clone.
6. Get a repository with `gh repo clone TIIR-official/<name>`.

## 1. Repositories

- **Names:** lowercase words joined by hyphens, saying what is inside, for example `flight-sim` or `ground-control`. Leave out dates, version numbers and people's names.
- **Private:** only Anas makes a repository public, and he picks its licence then. Private repositories have no licence file.
- **New repositories:** start every one from the template, then set its merge settings:

  ```bash
  gh repo create TIIR-official/<name> --private --template TIIR-official/repo-template --clone
  gh repo edit TIIR-official/<name> --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge
  ```

  The template gives you a README outline, a `.gitignore` and a `CLAUDE.md`. Fill in the README straight away. It says:
  - what the repository is;
  - how to set it up and run it;
  - where its large data lives;
  - who looks after it.
- **Never in git: passwords, keys and tokens.** Keep them in a `.env` file, which Git ignores. Commit a `.env.example` that lists only the names.
- **Large files stay out of git too:** files over 50 MB, logs, datasets and CAD exports. Keep them on the shared drive, and write in the README where they are.

## 2. Branches

- `main` always works. Nobody pushes to it directly. The one exception is the first push of a new repository.
- Work on a branch named `type/short-description`, in lowercase with hyphens. The types are:
  - `feature`: something new
  - `fix`: a repair
  - `docs`: documentation
  - `experiment`: a trial that may be thrown away
  - `chore`: tooling and clean-up

  Example: `fix/wind-gust-crash`.
- One topic per branch, for a few days at most. A branch is deleted once it is merged.

## 3. Commits

- The subject line is short and in the imperative, under 72 characters, for example "Add gust test". Then leave a blank line and write a few lines on why.
- Keep commits small and focused. Check `git status` and add files by name, never everything at once.
- If a secret gets committed:
  1. Change or revoke the secret first. Deleting the commit does not make it safe.
  2. Tell Anas.
  3. Remove the secret from the history.

## 4. Pull requests

- Every change to `main` comes through a pull request that follows the template: What, Why, How tested.
- Someone other than the author reviews it. While Anas is the only member, he reviews.
- Before merging:
  - checks and tests pass;
  - it runs the way the README says;
  - there are no conflicts.
- Use **Squash and merge** only. Each pull request becomes one clean commit on `main`, which is easy to undo.
- To bring a branch up to date, merge `main` into it (`git fetch`, then `git merge origin/main`) and fix any conflicts on the branch. Do not rebase a branch someone else uses, and never force-push.

## 5. Releases and issues

- Tag a version only when something is handed over, such as a flight build or a release to the team. Name it `vMAJOR.MINOR.PATCH` (for example `v1.2.0`) and add short release notes.
- Open one issue per bug or task, and use GitHub's default labels.

## 6. Who may do what

- **Owner:** Anas. He adds and removes members, changes settings, and is the only one who makes a repository public.
- **Members** get write access to the repositories they work on. **Outside people** get read access, given per repository.
- Members never create public repositories and never delete repositories. Two-factor sign-in is required.
- GitHub's free plan cannot lock `main` in private repositories or allow private-only repository creation, so these rules do that job. When the first teammate joins, TIIR moves to GitHub Team (US$4 per person per month) and `main` gets locked.

## 7. Claude chats

- Claude follows these rules in every TIIR repository.
- It does the Git work when asked: branches, commits, pushes, opening pull requests and pulling.
- It never pushes to `main`. It merges only when the person it works for says so in the chat.
- It never types a password or token. People sign in themselves.
