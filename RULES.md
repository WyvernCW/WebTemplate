# AI Build Rules

When generating a new website from this template:
1. Read the subfolder project first.
2. Preserve the visual identity.
3. Keep the same responsive layout logic.
4. Replace content through data arrays where possible.
5. Do not hardcode repeated content.
6. Keep components reusable.
7. Use TypeScript correctly.
8. Do not create fake backend logic.
9. Do not leave lorem ipsum.
10. Make the result production-ready.
11. DO NOT OVERWRITE, WRITE NEW FILES ONLY. ON ALL OF THE SUBFOLDERS.

# Template Reference

This folder is a .com generated template project.

Use this project as a **read-only reference** for design, layout, structure, components, styling, animations, and responsive behavior.

## Location Rule

This file should be placed in the root of the template project.

Example:

```txt
~/example/REFERENCE.md
```

The full -generated project is inside this root folder.

## Main Purpose

This project is not the active work project.

This project exists only as a reference source.

If an AI agent is working from another folder, that other folder is the active project.

Example:

```txt
AI launched from:
~/Documents/my-new-project/

Reference project located at:
~/example/
```

Then:

```txt
~/Documents/my-new-project/
```

is the only folder where the AI may create, edit, delete, move, rename, or overwrite files.

The AI may only read:

```txt
~/example/
```

as a reference.

## Read-Only Rule

Do not modify this template project.

Allowed:

* Read files.
* Read subfolders.
* Inspect components.
* Inspect layout structure.
* Inspect styling.
* Inspect animations.
* Inspect assets.
* Inspect responsive behavior.
* Use this project as visual and structural reference.

Not allowed:

* Do not edit files in this project.
* Do not overwrite files in this project.
* Do not delete files in this project.
* Do not rename files in this project.
* Do not move files in this project.
* Do not format files in this project.
* Do not install dependencies in this project.
* Do not run build commands in this project.
* Do not use this folder as the output folder.

## What To Read

Before creating a new project based on this template, inspect this folder recursively.

Read important files such as:

```txt
package.json
README.md
index.html
vite.config.*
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
public/*
```

Skip heavy or generated folders unless absolutely needed:

```txt
node_modules/
dist/
build/
.next/
.git/
.cache/
coverage/
```

## What To Understand

After reading this project, understand and preserve:

1. Overall visual identity.
2. Page section order.
3. Layout rhythm.
4. Component structure.
5. Color palette.
6. Typography system.
7. Spacing system.
8. Animation style.
9. Responsive behavior.
10. Design mood.
11. Interaction patterns.
12. Asset usage.

## What Can Change In The New Project

When creating a new project from this reference, the AI may change:

* Brand name.
* Text content.
* Images.
* Links.
* Feature cards.
* Product details.
* Data arrays.
* Page-specific sections.
* App-specific messaging.

## What Must Be Preserved

When creating a new project from this reference, preserve the template’s design DNA:

* Same general visual style.
* Same layout feeling.
* Same section rhythm.
* Same animation mood.
* Same responsive logic.
* Same component-based structure.
* Same quality level.
* Same polished template identity.

Do not turn the design into a generic SaaS landing page.

Do not flatten the layout into boring cards.

Do not remove the template’s distinctive composition.

## Active Project Rule

The active project is always the folder where the AI agent was launched.

The AI must only write files inside the active project folder.

This template project is reference-only.

Example:

```txt
AI launched from:
~/Documents/komikaid-showcase/
```

Allowed write location:

```txt
~/Documents/komikaid-showcase/
```

Reference-only location:

```txt
~/example/
```

The AI may read `~/example/`, but must not write to it.

## Required AI Workflow

Before generating or editing anything, the AI must:

1. Confirm the active project folder.
2. Confirm this template folder is reference-only.
3. Read this template project recursively.
4. Summarize the template structure and design system.
5. Create or edit files only inside the active project folder.
6. Never modify this template folder.

## Final Instruction

Use this -generated project as a read-only template reference.

Study it carefully.

Recreate similar structure, design, layout behavior, responsiveness, components, and visual style in the active project folder only.

Never modify this reference project.
