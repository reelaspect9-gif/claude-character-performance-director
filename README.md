# 2D Character Performance Director for Claude Code

Use during storyboarding and animation blocking to author purposeful acting beats, gaze, contact and character micro-movements in the approved 2D style.

## Install

1. Review the [agent definition](.claude/agents/character-performance-director.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-character-performance-director/main/.claude/agents/character-performance-director.md).
2. Save it as `.claude/agents/character-performance-director.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/character-performance-director.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `character-performance-director`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use character-performance-director on this assignment. Block the moment the character notices the empty chair. Give me the gaze target, movement of the reaching hand, and a held pose timed to the narration.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

The lead can see when the character noticed the event and what changed afterward. A narration-only timing pass remains provisional until checked against visible motion.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
