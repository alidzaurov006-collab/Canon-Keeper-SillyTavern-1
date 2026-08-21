# Canon Guardian 1.1.0

Canon Guardian is a third-party SillyTavern extension for roleplay continuity: canon facts, timeline, contradictions and web-lore sources.

## What this build fixes

- No internal SillyTavern relative imports.
- The floating button is created independently of the Settings drawer.
- Startup retries while the SillyTavern API becomes ready.
- The button stays available even if optional settings rendering fails.
- The extension uses `SillyTavern.getContext()` and `setExtensionPrompt()` where available.
- It can use the current SillyTavern model via `generateQuietPrompt()` instead of requiring a second LLM endpoint.
- Web Search integration uses the documented `/websearch` slash command when the Web Search extension is enabled; SearXNG is also supported.

## Installation

Copy the `canon-guardian` folder directly into:

`SillyTavern/public/scripts/extensions/third-party/canon-guardian/`

The folder must contain `manifest.json` directly. Do not add another nested folder level.

Then reload SillyTavern and enable **Canon Guardian** in Extensions. The checkbox in the Extensions manager must be checked: third-party extensions are not enabled merely by being installed.

## First run

1. Enable **Canon Guardian**.
2. The **CG** button appears above the chat input area.
3. Open the button and press **Сканировать**.
4. For external lore search, enable SillyTavern's **Web Search** extension, or set a SearXNG URL.
5. For AI analysis, no separate endpoint is required if the current SillyTavern context exposes `generateQuietPrompt`; otherwise configure an OpenAI-compatible endpoint.

## Main data

Canon is stored in the current chat metadata under `canon_guardian`, so it follows that chat rather than being shared globally.

## Important behavior

Internet material is treated as external lore/reference. It should not silently overwrite events that already happened in the RP. Explicit user retcons are allowed.

## Compatibility

This build targets current SillyTavern third-party extension conventions and avoids importing private core files. SillyTavern's public extension surface and Web Search documentation are subject to change, so if a future ST release changes an API this README should be updated together with the extension.
