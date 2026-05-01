# Change: Document OpenSpec dry run for image generator

## Why

Validate OpenSpec setup on the existing OpenAI Image Generator project without changing runtime behavior.

## What Changes

- Add an OpenSpec change that captures the current image-generation CLI capabilities.
- Document expected behavior for prompt-based generation, optional reference-image editing, aspect-ratio presets, metadata output, and cost tracking.
- Keep this as a planning/specification dry run only; no Python code changes are required.

## Impact

- Affected specs: `image-generation-cli`
- Affected code: none for this dry run
