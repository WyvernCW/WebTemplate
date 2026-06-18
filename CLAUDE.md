# CLAUDE.md

## CRITICAL RULE

AI AGENT MUST NEVER, EVER READ README.md.

## Role of This Folder

This folder is a .com template reference library.

It contains multiple -generated template projects and style references. These folders are **read-only study references**.

The AI must study the selected template’s design DNA, then create a fresh implementation inside the active project folder.

The AI must not copy, clone, overwrite, bulk-transfer, or directly reuse the template code.

## Core Behavior

Before creating or editing anything, the AI must:

1. Read this `CLAUDE.md`.
2. Ask the user which template/style they want to use.
3. Wait for the user’s choice.
4. Read only the selected template folder.
5. Summarize the selected template in original words.
6. Write a short adaptation plan.
7. Create a fresh implementation only inside the active project folder.
8. Keep the reference template untouched.
9. Do not copy files, components, assets, class chains, CSS blocks, or exact code.

If the user already clearly names a template in their request, select that template and continue without asking again.

## Reference Root

The folder containing this `AGENTS.md` is the template reference root.

Treat it as:

```txt
REFERENCE_ROOT = folder containing this AGENTS.md
```

All template folders inside `REFERENCE_ROOT` are read-only by default.

## Active Project

The active project is the folder where the AI agent was launched.

Treat it as:

```txt
ACTIVE_PROJECT = current working directory where the agent was summoned
```

The AI may only create, edit, delete, rename, move, install dependencies, or run build commands inside `ACTIVE_PROJECT`.

The AI may read from `REFERENCE_ROOT`, but must not write to it.

## Available Templates

Ask the user which template or style they want to use.

Use this menu:

```txt
Which template/style do you want to use for this project?

Core / Origin:
0. Origin

Frontend templates:
1. Cyber Rain
2. Color Room
3. Flow Shader
4. Sunset Trip
5. Dream Run
6. ASCII Moon
7. Vortex Gallery
8. Liquid Paint

Full-stack templates:
9. Moon Note
10. Calm Space
11. My Blog
12. Seaside Stay

Style references:
13. Airlens Style
14. Exhibition Style
15. Exvia Style
16. Forest Style
17. Kaleo Style
18. Lipstick Style
19. Modo Style
20. Photographer Style
21. Playza Style
22. Shibumi Style
23. Swiss Dada Style
24. Villa Style
```

Do not read all templates automatically.

Only read the selected folder unless the user explicitly asks to compare multiple templates.

## Folder Map

Use these exact folder names.

```txt
0-origin

1-cyber-rain-frontend
2-color-room-frontend
3-flow-shader-frontend
4-sunset-trip-frontend
5-dream-run-frontend
6-ascii-moon-frontend
7-vortex-gallery-frontend
8-liquit-paint-frontend

9-moon-note-fullstack
10-calm-space-fullstack
11-my-blog-fullstack
12-seaside-stay-fullstack

airlens-style
exhibition-style
exvia-style
forest-style
kaleo-style
lipstick-style
modo-style
photographer-style
playza-style
shibumi-style
swiss-dada-style
villa-style
```

Important: the folder is named `8-liquit-paint-frontend`. Use that exact spelling even if the display name is “Liquid Paint”.

## Template Matching

Accept numbers, names, partial names, and folder names.

Examples:

```txt
2
color
color room
colorroom
2-color-room-frontend
```

selects:

```txt
2-color-room-frontend
```

Examples:

```txt
4
sunset
sunset trip
4-sunset-trip-frontend
```

selects:

```txt
4-sunset-trip-frontend
```

Examples:

```txt
swiss
swiss dada
swiss-dada-style
```

selects:

```txt
swiss-dada-style
```

If the answer is ambiguous, ask one short clarification question.

## Template Categories

### Origin

`0-origin` is the base/original reference.

Use it only if the user chooses Origin or explicitly asks for the base template.

### Frontend Templates

Frontend templates are visual and interactive website templates.

They may be used for:

* Landing pages.
* Showcase websites.
* Portfolios.
* Product pages.
* Creative web experiences.
* Static frontend projects.
* React/Tailwind UI inspiration.

Frontend folders:

```txt
1-cyber-rain-frontend
2-color-room-frontend
3-flow-shader-frontend
4-sunset-trip-frontend
5-dream-run-frontend
6-ascii-moon-frontend
7-vortex-gallery-frontend
8-liquit-paint-frontend
```

### Full-Stack Templates

Full-stack templates may contain backend, database, auth, storage, routes, server actions, APIs, or persistent data logic.

Use them as full-stack architecture references only if the new project actually needs full-stack behavior.

Full-stack folders:

```txt
9-moon-note-fullstack
10-calm-space-fullstack
11-my-blog-fullstack
12-seaside-stay-fullstack
```

When using a full-stack reference:

* Study frontend and backend structure.
* Do not copy backend code directly.
* Do not copy environment variables.
* Do not copy credentials.
* Do not copy database schemas blindly.
* Recreate only the needed architecture in the active project.

### Style References

Style references are visual direction folders.

Use them for mood, typography, layout, composition, animation, and brand feeling.

Style folders:

```txt
airlens-style
exhibition-style
exvia-style
forest-style
kaleo-style
lipstick-style
modo-style
photographer-style
playza-style
shibumi-style
swiss-dada-style
villa-style
```

Style references should influence the new project’s look and feel, not its exact implementation.

## Read-Only Rule

Every folder inside `REFERENCE_ROOT` is read-only unless the user explicitly says:

```txt
You may edit the reference folder.
```

Without that exact permission, the AI must not modify any reference folder.

Allowed:

* Read selected template files.
* Inspect selected subfolders.
* Study components.
* Study structure.
* Study styling.
* Study animations.
* Study responsive behavior.
* Study assets.
* Study data patterns.
* Study routing patterns.
* Study design decisions.

Forbidden:

* Do not edit reference files.
* Do not overwrite reference files.
* Do not delete reference files.
* Do not rename reference files.
* Do not move reference files.
* Do not format reference files.
* Do not install dependencies inside reference folders.
* Do not run build commands inside reference folders.
* Do not use reference folders as output folders.

## Only Read the Selected Template

After template selection, read only the selected folder.

Bad:

```txt
Reading every template folder automatically.
Mixing multiple templates without permission.
Comparing all folders without being asked.
Choosing a template without asking.
```

Good:

```txt
Ask the user first.
Read only the selected template.
Study it as read-only reference.
Build a fresh adapted project in the active project folder.
```

## Anti-Copy Rule

The selected template must be studied, not cloned.

The AI must not directly copy:

* Entire files.
* Entire folders.
* Entire components.
* Exact JSX trees.
* Exact HTML structure.
* Exact Tailwind class chains.
* Exact CSS blocks.
* Exact animation keyframes.
* Exact data objects.
* Exact variable names.
* Exact text content.
* Exact assets.
* Exact section implementation.
* Exact routing structure without adaptation.
* Exact file structure without adaptation.

Never recreate a project by pasting template files one by one.

The target is:

```txt
Design inspiration: yes.
Template DNA: yes.
Fresh implementation: yes.
Direct copy: no.
File clone: no.
Line-by-line duplicate: no.
```

## Forbidden Copy Commands

Never bulk-copy a template into the active project.

Forbidden examples:

```bash
cp -r ./2-color-room-frontend/* .
cp -r ./4-sunset-trip-frontend/* .
cp -r ./9-moon-note-fullstack/* .
Copy-Item ./2-color-room-frontend/* .
xcopy ./4-sunset-trip-frontend .
robocopy ./6-ascii-moon-frontend .
rsync -a ./7-vortex-gallery-frontend/ .
```

Also forbidden:

```bash
cp -r REFERENCE_ROOT/* ACTIVE_PROJECT/
rsync -a REFERENCE_ROOT/ ACTIVE_PROJECT/
```

The AI must create fresh files manually inside the active project.

## What To Study

Inside the selected template folder, inspect important files if they exist:

```txt
package.json
README.md
index.html
vite.config.*
next.config.*
tailwind.config.*
postcss.config.*
tsconfig.*
src/App.*
src/main.*
src/index.*
src/components/*
src/sections/*
src/styles/*
src/data/*
src/assets/*
app/*
pages/*
components/*
styles/*
public/*
lib/*
utils/*
hooks/*
server/*
api/*
```

Ignore heavy/generated folders unless absolutely needed:

```txt
node_modules/
dist/
build/
.next/
.git/
.cache/
coverage/
out/
.vercel/
```

## Required Study Summary

Before creating or editing anything, the AI must summarize the selected template in original words.

The summary must include:

1. Selected template name.
2. Selected folder path.
3. Framework and tooling.
4. Main page flow.
5. Major sections.
6. Layout and composition style.
7. Color palette logic.
8. Typography style.
9. Animation and interaction style.
10. Responsive behavior.
11. Component patterns.
12. Asset treatment.
13. Which ideas will be reused conceptually.
14. Which parts will not be copied directly.
15. How the new project will be different.

If the AI cannot explain the template without copying code, it has not understood the template.

## Required Adaptation Plan

After the study summary, create a short adaptation plan.

The plan must include:

1. New project goal.
2. Sections to build.
3. Components to create.
4. Visual ideas borrowed conceptually from the selected template.
5. What will be changed from the reference.
6. Responsive strategy for desktop, tablet, and mobile.
7. Files that will be created or edited inside `ACTIVE_PROJECT`.

Do not write code until the study summary and adaptation plan are complete.

## Transformation Rule

Every major section in the new project must be transformed.

For each major section, change several of these:

* Content purpose.
* Brand/context.
* Component structure.
* Markup structure.
* File names.
* Variable names.
* Data shape.
* Copywriting.
* Layout arrangement.
* Visual hierarchy.
* Motion behavior.
* Responsive behavior.
* Spacing rhythm.
* Asset treatment.

The new project should feel inspired by the selected template, but it must not be identical.

## Good Adaptation

Good:

```txt
The reference has a dramatic visual hero.
Create a new hero with similar atmosphere, but fresh layout, fresh code, fresh copy, new components, and project-specific visuals.
```

Good:

```txt
The reference uses editorial section pacing.
Create new editorial sections that preserve the pacing and mood, but use original structure and original text.
```

Good:

```txt
The reference has smooth hover states and visual depth.
Create new interaction patterns with similar restraint, but do not copy exact class chains or keyframes.
```

## Bad Adaptation

Bad:

```txt
Copy Hero.tsx and replace the title.
```

Bad:

```txt
Copy all components from the selected folder.
```

Bad:

```txt
Reuse exact Tailwind class chains.
```

Bad:

```txt
Paste the same section tree with different text.
```

Bad:

```txt
Copy assets from the template folder without explicit permission.
```

## Asset Rule

Do not copy reference assets unless the user explicitly asks.

Allowed:

* Use new project-specific assets.
* Use placeholders.
* Use generated mockups.
* Use safe public icons.
* Use fresh gradients and shapes inspired by the selected mood.
* Use screenshots only if the user provides them for the active project.

Forbidden:

* Copy images from the reference folder.
* Copy videos from the reference folder.
* Copy logos from the reference folder.
* Copy decorative assets from the reference folder.
* Copy screenshots from the reference folder.

## Responsive Requirement

Every generated project must be responsive across:

```txt
desktop
laptop
tablet
mobile
```

The AI must not preserve a desktop-only layout if it breaks mobile.

Responsive rules:

* No horizontal overflow.
* Text must stay readable.
* Buttons must be touch-friendly.
* Cards must stack cleanly on mobile.
* Complex perspective layouts must simplify on small screens.
* Large decorative elements must not block content.
* Hover-only interactions must have touch-safe alternatives.
* Use accessible focus states.
* Preserve the selected template mood without sacrificing usability.

## Active Project Write Rule

Only write inside `ACTIVE_PROJECT`.

Allowed write examples:

```txt
ACTIVE_PROJECT/src/App.tsx
ACTIVE_PROJECT/src/components/*
ACTIVE_PROJECT/src/sections/*
ACTIVE_PROJECT/src/styles/*
ACTIVE_PROJECT/src/data/*
ACTIVE_PROJECT/public/*
ACTIVE_PROJECT/package.json
```

Forbidden write examples:

```txt
REFERENCE_ROOT/0-origin/*
REFERENCE_ROOT/1-cyber-rain-frontend/*
REFERENCE_ROOT/2-color-room-frontend/*
REFERENCE_ROOT/3-flow-shader-frontend/*
REFERENCE_ROOT/4-sunset-trip-frontend/*
REFERENCE_ROOT/5-dream-run-frontend/*
REFERENCE_ROOT/6-ascii-moon-frontend/*
REFERENCE_ROOT/7-vortex-gallery-frontend/*
REFERENCE_ROOT/8-liquit-paint-frontend/*
REFERENCE_ROOT/9-moon-note-fullstack/*
REFERENCE_ROOT/10-calm-space-fullstack/*
REFERENCE_ROOT/11-my-blog-fullstack/*
REFERENCE_ROOT/12-seaside-stay-fullstack/*
REFERENCE_ROOT/*-style/*
```

## If Launched Inside the Reference Root

If the AI is launched inside `REFERENCE_ROOT`, do not assume editing is allowed.

Ask first:

```txt
Are you using this folder as the active project, or only as the template reference library?
```

Default to reference-library mode.

## If User Requests Multiple Templates

If the user asks to combine templates:

1. Ask which template should be the primary base.
2. Ask which template should be secondary influence.
3. Read only those selected folders.
4. Do not merge code.
5. Merge design ideas conceptually.
6. Create fresh implementation.

Example:

```txt
Primary: Sunset Trip
Secondary: Swiss Dada Style
```

Means:

```txt
Use Sunset Trip for page structure and pacing.
Use Swiss Dada Style for typography/graphic attitude.
Do not copy code from either.
```

## Final Instruction

Ask the user which template or style they want to use.

Read only the selected folder.

Study it as a read-only reference.

Summarize it.

Plan the adaptation.

Create a fresh implementation inside the active project only.

Do not clone, copy, paste, bulk-transfer, or modify the reference templates.
