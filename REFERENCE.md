# Template Study Reference

This folder is a .com generated template project.

This project is a **read-only study reference**, not a source folder to copy from.

The AI may inspect this project to understand the design system, layout logic, component patterns, animations, responsive behavior, and visual direction.

The AI must not copy this project file-by-file or line-by-line.

## Core Rule

Study this project.

Do not clone this project.

The goal is to create a new project with a similar design spirit, not an identical duplicate.

## Reference Location

This file should be placed in the root of the template project.

Example:

```txt
~/example/REFERENCE.md
```

This entire folder is reference-only.

## Active Project Rule

The active project is the folder where the AI agent was launched.

Example:

```txt
AI launched from:
~/Documents/new-showcase/
```

Then the AI may only create or edit files inside:

```txt
~/Documents/new-showcase/
```

The AI may read this reference folder:

```txt
~/example/
```

but must not modify it.

## Read-Only Rule

Do not modify this reference project.

Allowed:

* Read files.
* Inspect folders.
* Study components.
* Study styles.
* Study animations.
* Study responsive behavior.
* Study page structure.
* Study naming patterns.
* Study design decisions.

Not allowed:

* Do not edit this project.
* Do not overwrite this project.
* Do not delete files from this project.
* Do not rename files in this project.
* Do not move files from this project.
* Do not format this project.
* Do not install dependencies in this project.
* Do not run build commands in this project.
* Do not copy files directly from this project into the active project.

## Anti-Copy Rule

The AI must not directly copy code from this reference project.

Forbidden behavior:

```txt
Copying entire files.
Copying entire components.
Copying exact JSX structure.
Copying exact CSS/Tailwind class chains.
Copying exact animations.
Copying exact data objects.
Copying exact file names when not necessary.
Copying exact section order without adapting it.
Copying exact text content.
Copying exact asset names.
Copying exact variable names.
```

The AI must not use commands like:

```bash
cp -r ~/example/* .
Copy-Item ~/example/* .
xcopy ~/example .
robocopy ~/example .
rsync -a ~/example/ .
```

The AI must not recreate the project by pasting each file one by one.

## What The AI Should Do Instead

The AI should extract design principles, then create a fresh implementation.

Study:

1. Overall visual identity.
2. Page flow.
3. Section rhythm.
4. Layout composition.
5. Color palette logic.
6. Typography hierarchy.
7. Spacing system.
8. Component relationships.
9. Animation style.
10. Responsive behavior.
11. Interaction patterns.
12. Visual mood.

Then create a new project using original code.

The new project should feel inspired by the reference, but it must not be a direct copy.

## Required Study Summary

Before writing any code, the AI must summarize the reference in its own words.

The summary must include:

1. What framework the reference uses.
2. What the main sections are.
3. What the layout style feels like.
4. What the color system is.
5. What the typography style is.
6. What animations or interactions exist.
7. How responsiveness works.
8. Which ideas will be reused conceptually.
9. Which parts will not be copied directly.
10. How the new project will be different.

If the AI cannot explain the template without copying code, it has not understood the reference.

## Transformation Requirement

Every part of the new project must be transformed.

The AI must change at least one of these for every major section:

* Layout arrangement.
* Component structure.
* Content purpose.
* Naming.
* Data structure.
* Copywriting.
* Visual emphasis.
* Interaction behavior.
* Responsive layout.
* Spacing rhythm.

The new project may preserve the same design mood, but it must not preserve the exact implementation.

## Similarity Limit

The new project should be:

```txt
Inspired by the reference: yes.
Structurally identical: no.
File-by-file copied: no.
Line-by-line copied: no.
Visually related: yes.
Functionally adapted: yes.
```

Aim for:

```txt
70% design inspiration
30% new product-specific adaptation
0% direct file copying
```

## Good Adaptation Example

Good:

```txt
The reference has a cinematic hero with a strong center visual.
Create a new cinematic hero for the active project, but use different JSX structure, different component names, different content, different image treatment, and adapted responsive behavior.
```

Bad:

```txt
Copy Hero.tsx from the reference and replace the title.
```

Good:

```txt
The reference uses warm editorial cards.
Create new cards with similar mood, but write fresh markup, fresh data arrays, fresh classes, and project-specific copy.
```

Bad:

```txt
Copy the exact card component and change the labels.
```

## File Creation Rule

All new files must be created from scratch inside the active project.

Do not paste full files from the reference.

Use the reference only to guide decisions.

Allowed new files:

```txt
./src/App.tsx
./src/components/*
./src/sections/*
./src/data/*
./src/styles/*
./public/*
```

Forbidden:

```txt
Direct copies from ~/example/
Exact duplicates of reference components
Exact duplicates of reference CSS files
Exact duplicates of reference data files
```

## Component Rule

The AI may create similar component categories, but not identical copied components.

Allowed:

```txt
Hero section inspired by the reference hero.
Gallery section inspired by the reference gallery.
Editorial section inspired by the reference editorial layout.
Footer inspired by the reference footer mood.
```

Not allowed:

```txt
Same component code.
Same prop structure without reason.
Same className chains.
Same animation code.
Same layout tree.
Same hardcoded content.
```

## Style Rule

The AI may reuse the design direction, but not exact styling.

Allowed:

* Similar color mood.
* Similar spacing philosophy.
* Similar typography hierarchy.
* Similar motion feel.
* Similar section pacing.

Not allowed:

* Exact Tailwind class chains copied from reference.
* Exact CSS blocks copied from reference.
* Exact animation keyframes copied from reference.
* Exact color values copied everywhere without adapting.
* Exact responsive breakpoints copied blindly.

## Asset Rule

Do not copy reference assets unless the user explicitly asks.

Allowed:

* Use placeholders.
* Use new images.
* Use generated mockups.
* Use public-safe icons.
* Use project-specific assets.

Not allowed:

* Copy image files from the reference.
* Copy videos from the reference.
* Copy logos from the reference.
* Copy decorative assets from the reference.

## Required Build Process

When creating a new project from this reference, follow this process:

1. Read this `REFERENCE.md`.
2. Read the reference project recursively.
3. Ignore heavy folders like `node_modules`, `dist`, `build`, `.next`, `.git`, `.cache`, and `coverage`.
4. Write a short study summary.
5. Write an adaptation plan.
6. Create fresh files in the active project only.
7. Use original code.
8. Preserve design mood, not exact implementation.
9. Make the new project responsive.
10. Do not copy-paste files from this reference.

## Final Instruction

This template project is a study source.

The AI must learn from it, not duplicate it.

Create new work in the active project folder only.

Use original implementation.

Preserve the template’s design DNA, but do not copy the template’s code.
