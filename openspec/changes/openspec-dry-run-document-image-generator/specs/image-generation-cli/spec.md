# image-generation-cli Specification

## ADDED Requirements

### Requirement: Generate images from a text prompt

The CLI SHALL accept a text prompt and request image generation from the configured OpenAI image model.

#### Scenario: User provides a prompt

- **WHEN** the user runs the CLI with `--prompt`
- **THEN** the CLI requests image generation using that prompt
- **AND** saves generated image files under an `outputs/<timestamp>/` directory

### Requirement: Support aspect-ratio presets

The CLI SHALL support ChatGPT-style aspect-ratio presets and convert them into supported image sizes.

#### Scenario: User requests portrait output

- **WHEN** the user passes `--ratio portrait` or an equivalent portrait aspect ratio
- **THEN** the CLI resolves the request to a portrait image size

#### Scenario: User passes explicit size

- **WHEN** the user passes both `--size` and `--ratio`
- **THEN** the explicit `--size` takes precedence

### Requirement: Support reference-image editing

The CLI SHALL support an optional reference image for edit or variation workflows.

#### Scenario: User provides a reference image

- **WHEN** the user passes `--reference-image` or `--image`
- **THEN** the CLI calls the image-editing path with the provided file

### Requirement: Save generation metadata

The CLI SHALL save metadata next to generated images.

#### Scenario: Generation succeeds

- **WHEN** images are saved
- **THEN** metadata is saved with prompt, model/options, ratio or size information, token usage when available, and cost information when calculable
