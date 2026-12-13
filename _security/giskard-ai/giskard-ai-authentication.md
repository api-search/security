---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Giskard Hub uses an API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Giskard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Giskard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Giskard
provider_slug: giskard-ai
scheme_count: 1
schemes:
- evidence: The SDK reads your Hub URL and API key from environment variables.
  header: Authorization
  how_to_obtain: Copy the API Key value from the Hub UI (user badge bottom‑left) and set it in the GISKARD_HUB_API_KEY environment variable or pass it to the client constructor.
  location: header
  name: API Key
  type: apiKey
slug: giskard-ai-authentication
source_filename: giskard-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.giskard.ai/hub/sdk/quickstart
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.giskard.ai/hub/sdk/quickstart\nsources:\n- https://docs.giskard.ai/hub/sdk/quickstart\n- https://docs.giskard.ai/hub/ui/setup\n- https://docs.giskard.ai/hub/ui/setup/agents\n- https://docs.giskard.ai/hub/ui/setup/knowledge-bases\ndescription: Authentication for Giskard Hub uses an API key.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: The SDK reads your Hub URL and API key from environment variables.\n  location: header\n  header: Authorization\n  how_to_obtain: Copy the API Key value from the Hub UI (user badge bottom‑left) and set it in the GISKARD_HUB_API_KEY environment variable or\n    pass it to the client constructor.\nnote: No OAuth2, HTTP bearer, or other authentication schemes are documented on the provided pages.\ndocs: https://docs.giskard.ai/hub/sdk/quickstart\n"
source_yaml_url: https://artifacts.apis.io/giskard-ai/authentication/giskard-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Security
- Red Teaming
- LLM
---
