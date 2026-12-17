# MEP Clashes (light-mep-clash-check skill)

A Claude skill (plugin) that finds clashes between ceiling light fixtures and the MEP services above the false ceiling (ducts, PPR, CDP condensate, FCU/IDU, copper refrigerant, drainage). It works from a folder of lighting datasheets plus MEP, RCP and architectural drawings, marks each clash on a copy of the drawing and proposes a solution.

## How it works
0. Sort the project folder into Lighting, MEP above ceiling, RCP and Architectural.
1. Read each light fixture's body height, recess depth and driver space from its datasheet.
2. Read the levels of every service near each light (BOD, COP, IL, BOU).
3. Read the ceiling level (FCL) from the RCP and the slab soffit from the architectural drawings, then work out the ceiling void.
4. Compare the fixture depth with the space left under each service, mark the clashes and give a solution for each one.

The original files are never changed. The skill works on copies.

## Files
- `.claude-plugin/plugin.json`: plugin manifest
- `skills/light-mep-clash-check/SKILL.md`: the skill instructions

## Install
Add this repository as a plugin in Claude, or copy `skills/light-mep-clash-check` into your `~/.claude/skills/` folder.
