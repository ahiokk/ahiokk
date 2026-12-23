# One memory, two computers

*How I sync Claude Code's notes with Git*

[Original article on Habr, in Russian](https://habr.com/ru/articles/1090488/)

I finished part of a project on my laptop one evening. The next morning, back at my desktop, I had to explain to the assistant what we'd done. It was the second time that week. I'd already given it a folder for project notes. The folder was on the other computer.

I keep the notes in Markdown. I use Obsidian to browse them, but the assistant just reads the files. A short index points to the right project, and the project notes record decisions, measurements and what to try next. A single folder can cover work that spans several code repositories.

## Where Git fits

I put the notes in a private repository and attached two hooks to Claude Code.

1. `SessionStart` clones the notes on a new machine or pulls changes on an existing one. The assistant sees whether the update worked, so it knows when it's reading an older local copy.
2. `Stop` checks for edits. If anything changed, the script commits the notes, rebases on the remote branch and pushes. The commit message includes the machine name so I can tell where an edit came from.

The first time I opened a session on the laptop, the notes arrived without a separate setup step.

## The conflict I caused

I'd left the Obsidian Git plugin running. The plugin merged changes while the hook rebased them. One day the plugin committed the assistant's edits midway through a session, pulled a change from the laptop and left conflict markers in the index. That was the very file the assistant opened to decide what to read.

I resolved the conflict by hand and turned off the second sync path. Now one tool owns synchronization. I want a failed push to be visible to me, and a failed pull to be visible to the assistant before it starts work.

[Back to my profile](https://github.com/ahiokk)
