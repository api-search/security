---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vibekit-bot-openapi-generated.yml
  format: yaml
  label: VibeKit API
  slug: vibekit-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibekit-bot/openapi/_ae-authored/vibekit-bot-openapi-generated.yml
auth_types: []
description: Authentication methods supported by VibeKit for Anthropic and OpenAI providers
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VibeKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: VibeKit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VibeKit
provider_slug: vibekit-bot
scheme_count: 1
schemes:
- evidence: The body is URL‑safe so the key can travel in headers and querystrings without escaping, but you should still treat it as a secret and pass it via the x-api-key header, not a URL parameter.
  header: x-api-key
  how_to_obtain: Create a key in console.anthropic.com → Settings → API Keys → "Create Key" and copy it once.
  location: header
  name: Anthropic API Key
  type: apiKey
slug: vibekit-bot-authentication
source_filename: vibekit-bot-authentication.yml
source_heading: Authentication Profile
source_url: https://vibekit.bot/anthropic-api-key-format
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vibekit.bot/anthropic-api-key-format\nsources:\n- https://vibekit.bot/anthropic-api-key-format\n- https://vibekit.bot/openai-api-key-format\n- https://vibekit.bot/byok-ai-agent\ndescription: Authentication methods supported by VibeKit for Anthropic and OpenAI providers\nschemes:\n- type: apiKey\n  name: Anthropic API Key\n  evidence: The body is URL‑safe so the key can travel in headers and querystrings without escaping, but you should still treat it as a secret\n    and pass it via the x-api-key header, not a URL parameter.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in console.anthropic.com → Settings → API Keys → \"Create Key\" and copy it once.\ndocs: https://vibekit.bot/anthropic-api-key-format\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vibekit-bot/authentication/vibekit-bot-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Development
- Bots
- Platform
---
