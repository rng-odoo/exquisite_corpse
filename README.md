# The Exquisite Corpse

We write one story together, one sentence and one Git command at a time.

## The rules

1. Read only the last line of `story.md`. No peeking at the rest!
2. Add one sentence at the very end, on its own line, and save.
   If the last line is unfinished, complete it.
3. Merge it into `main` through a pull request, then call the next player.

In part 2 you play in pairs. Your trainer gives you a number: pair 1 writes in
`pairs/pair-1.md`, pair 2 in `pairs/pair-2.md`, and so on.

---

<details>
<summary><b>For trainers: how to run a session</b> (click to open)</summary>

### How it works

`rng-odoo/exquisite_corpse_template` is the template. Never play in it: each session gets its own fresh copy, named `exquisite_corpse`. Participants are added to that copy, never to the template.

### 1. First time only: get access to the template

The template is private. Ask its owner, `rng-odoo`, to add your GitHub account as a collaborator, then accept the invitation (by email or on the repo page). Access also lets you change the template, so please agree on changes with the owner first.

### 2. Before the session

1. Open the [template](https://github.com/rng-odoo/exquisite_corpse_template) and click **Use this template > Create a new repository**.
   - Owner: your own account
   - Name: `exquisite_corpse`
   - Visibility: **Private**
   - Leave "Include all branches" unticked
2. **Not `rng-odoo`? Change the address in your slides.** Three slides, "Before we start", "Clone the story" (and its notes) and "Push your branch", say `rng-odoo/exquisite_corpse`: replace `rng-odoo` with your account.
3. Collect the participants' GitHub usernames and invite them **to the new repo**: Settings > Collaborators > Add people.
   - Do it one or two days before: invitations expire after 7 days.
   - Everyone must **accept** the invitation. Until then, they can't even clone.
4. Clone the new repo on your laptop (replace `OWNER` with your account):

   ```bash
   git clone git@github.com:OWNER/exquisite_corpse.git
   cd exquisite_corpse
   ```

5. More than 6 pairs? Add `pairs/pair-7.md` and so on, each with a first line, and push.

### 3. During the session

- **Slide "Write the first sentence":** once everyone has cloned, `story.md` is still empty, on purpose. Start the story live, on the projector, with any opening you like. The slide does it in VS Code; the same thing in the terminal only, for example:

  ```bash
  echo "Last week, I noticed Fabien across the street and" >> story.md
  git add story.md
  git commit -m "Opening sentence"
  git push
  ```

  An unfinished sentence like this one works well: the first player completes it on the next line. If you type in an editor instead, press Enter at the end of the line.
- **Slides "Now open your own story.md" and "Get the opening sentence":** participants find their file still empty, then get your sentence with `git pull`.
- **Slide "When stories collide":** give each pair its number, and decide who is player A and player B.

### 4. After the session

1. Rename the repo: Settings > General > Repository name > `exquisite_corpse_YYYY-MM-DD`. The name `exquisite_corpse` is then free for your next session.
2. **Then** archive it: Settings > General > Danger Zone > Archive this repository. It becomes read-only, and participants can still read their story.
3. Rename your local folder too:

   ```bash
   cd ..
   mv exquisite_corpse exquisite_corpse_YYYY-MM-DD
   ```

Two sessions at the same time from the same account? Give the second repo another name, and change the address in that session's slides.

### If something goes wrong

| Message | Cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | The SSH key isn't on their GitHub account | Slide "Connect to GitHub with an SSH key" and its notes |
| `Repository not found` | Invitation missing, expired or not accepted, or wrong address | Check Settings > Collaborators and the address |
| `no changes added to commit` | `git add` was skipped | `git add`, then commit again |
| `nothing to commit` | The file wasn't saved | Save, `git add`, commit again |
| `rejected` on the first push | Someone already uses that branch name | `git branch -m NEW_NAME`, then `git push -u origin NEW_NAME` |
| `rejected` after a rebase | Normal: the history was rewritten | `git push --force-with-lease` |
| Two sentences on the same line | The previous player didn't end the line | Open the whole folder in VS Code, not only the file: the repo's settings add the line break on save |

### Changing the template

Edit the template itself, not a session copy, then commit and push to `main`. Only copies created afterwards get the change.

</details>
