# Vault Rules

## Before you change anything
- Pull first.
- Check nobody else is editing that note. If unsure, ask in the group chat. Two people editing the same note = merge conflict.
- Everyone works on `master`. No branches.

## Changing notes
- Meetings: only the minute-taker edits during the meeting. Others add comments after.
- Tasks: change status through dotpm only. Don't hand-edit task files unless you have notes you want to link in there.
- Don't delete other people's notes. Ask first.

## Changing structure (folders, templates, plugins)
- Ask the group first. Templates and plugins affect everyone.
- Plugins: propose → group agrees → one person installs and pushes. Everyone runs plugin code, so no surprise installs.
  - Want a plugin just for yourself? Add its folder to `.git/info/exclude` and don't commit changes to `.obsidian/community-plugins.json`.
- Templates: test on a throwaway note before pushing. Delete the test note after.

## Committing
- Commit messages say what changed, but don't have to be super specific.
- Push when you're done.

## If something goes wrong
- Merge conflict? Don't panic-delete. Ping the group. Git keeps history, so nothing is truly lost.