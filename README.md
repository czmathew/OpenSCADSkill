# OpenSCAD Skill for Claude

A Claude skill for writing and debugging OpenSCAD 3D modeling code.

## Installation

### Claude Web (claude.ai)

1. Go to **Settings > Capabilities**
2. Enable "Code execution and file creation"
3. Click **Upload skill** and select `openscad-skill.zip`

### Claude Desktop

1. Go to **Settings > Capabilities**
2. Click **Upload skill** and select `openscad-skill.zip`

### Claude Code

Extract the zip and place the `openscad/` folder in:

```
~/.claude/skills/openscad/
```

Or for project-specific use:

```
your-project/.claude/skills/openscad/
```

## Usage

Once installed, Claude will automatically use this skill when you ask about OpenSCAD, `.scad` files, or 3D modeling with CSG operations.

## Contents

- `SKILL.md` - Core language guide with syntax, primitives, and best practices
- `REFERENCE.md` - Complete API reference for all OpenSCAD functions

## More Information

- [Official Skills Documentation](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [OpenSCAD Official Site](https://openscad.org/)
