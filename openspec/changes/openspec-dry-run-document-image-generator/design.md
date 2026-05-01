# Design: OpenSpec dry run for image generator

## Context

The project is a Python CLI around the OpenAI Images API. It already supports text-to-image generation, optional reference-image editing, ratio presets, metadata files, and cost reporting.

## Approach

Use OpenSpec to describe current behavior as requirements and scenarios. This validates that the generated OpenSpec tool files and project structure can represent the project without executing implementation work.

## Non-goals

- No API call will be made.
- No generated images will be created.
- No source-code behavior will be changed.

## Verification

- `openspec validate openspec-dry-run-document-image-generator`
- Existing project tests remain the source of truth for implementation behavior.
