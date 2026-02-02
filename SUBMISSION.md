## Environment Setup

I cloned the `trp1-ai-artist` repository and set up the project using `uv` as the Python package manager.

### APIs Configured
- Google Gemini API
  - Used for:
    - Lyria (instrumental music generation)
    - Veo (video generation)

### Configuration
- Created a `.env` file from `.env.example`
- Added the `GEMINI_API_KEY` for provider authentication

### Verification
- Successfully ran:
  - `ai-content --help`
  - `ai-content list-providers`
  - `ai-content list-presets`

### Issues Encountered
- Initially encountered a missing `--prompt` error when running the music command
- Resolved by reviewing CLI help and providing an explicit prompt

## Codebase Understanding

### High-Level Architecture
The project is structured as a modular AI content generation framework with clear separation of concerns:

- CLI layer for user interaction
- Pipelines for orchestration
- Providers for external AI services
- Presets for optimized generation parameters

### Providers
Providers are implemented under `src/ai_content/providers/` and encapsulate vendor-specific logic.

- **Lyria (Gemini)**: Instrumental music generation
- **MiniMax (AIMLAPI)**: Music generation with vocals and lyrics
- **Veo (Gemini)**: Text-to-video generation

Each provider:
- Reads API keys from environment variables
- Handles request formatting
- Saves generated outputs to disk

### Pipelines
Pipelines act as a provider-agnostic execution layer.  
They validate inputs, select the appropriate provider, and manage the generation lifecycle from prompt to output file.

### Presets
Presets are defined in YAML files under `presets/` and provide predefined configurations such as BPM, mood, and aspect ratio.

Adding a new preset only requires adding a new YAML entry, without modifying pipeline or provider code.

### CLI
The CLI (`cli.py`) exposes commands like:
- `music`
- `video`
- `list-providers`
- `list-presets`

Each command maps user input directly to pipeline execution.

## Generation Log

### Music Generation (Instrumental)
- Provider: Lyria (Google Gemini)
- Preset: Jazz
- Duration: 30 seconds
- Prompt: "Smooth late-night jazz with soft piano and saxophone"
- Output: WAV file (~5 MB)

### Video Generation
- Provider: Veo (Google Gemini)
- Preset: Nature
- Duration: 5 seconds
- Aspect Ratio: Default preset
- Output: MP4 video

### Bonus: Music Video
- Combined generated audio and video using FFmpeg
- Ensured audio length matched video duration

## Challenges & Solutions

- Encountered a required `--prompt` argument error when using style presets
  - Investigated CLI help output
  - Learned that presets modify generation but do not replace prompts

- Received experimental API warnings from Lyria
  - Confirmed generation was successful
  - Documented warning as expected behavior

## Insights & Learnings

- The provider abstraction makes it easy to add new AI vendors
- Preset-driven generation improves reliability and UX
- Pipelines provide a clean separation between CLI input and provider logic
- Compared to single-model tools, this system feels production-oriented and extensible

## Links
- YouTube (Unlisted): <your link>
- GitHub Repository: <your fork>
