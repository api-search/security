---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VoiceOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: VoiceOS declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: VoiceOS
provider_slug: voiceos
scheme_count: 3
schemes:
- docs: https://docs.voiceos.com/integrations/reference/manifest
  evidence: 'auth defaults to { "kind": "none" }'
  name: none
  type: none
- docs: https://docs.voiceos.com/integrations/setup-fields
  evidence: '"auth" : { "kind" : "apiKey" , "fields": [...] } -- setup fields collected by VoiceOS'
  how_to_obtain: User provides the third-party API key via the VoiceOS setup form
  location: environment variable
  name: apiKey
  type: apiKey
- docs: https://docs.voiceos.com/integrations/reference/manifest
  evidence: oauth2 is in the contract today; the VoiceOS-brokered login flow ships later
  name: oauth2 (reserved)
  status: reserved
  type: oauth2
slug: voiceos-authentication
source_filename: voiceos-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.voiceos.com/integrations/setup-fields
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local), reviewed\nsource: https://docs.voiceos.com/integrations/setup-fields\nsources:\n- https://docs.voiceos.com/integrations/setup-fields\n- https://docs.voiceos.com/integrations/reference/manifest\nscope: VoiceOS publishes no authenticated HTTP API. These are the auth kinds an integration manifest can declare for the THIRD-PARTY service it calls; VoiceOS collects, stores (encrypted) and injects the credentials.\nschemes:\n- type: none\n  name: none\n  evidence: 'auth defaults to { \"kind\": \"none\" }'\n  docs: https://docs.voiceos.com/integrations/reference/manifest\n- type: apiKey\n  name: apiKey\n  evidence: '\"auth\" : { \"kind\" : \"apiKey\" , \"fields\": [...] } -- setup fields collected by VoiceOS'\n  location: environment variable\n  how_to_obtain: User provides the third-party API key via the VoiceOS setup form\n  docs: https://docs.voiceos.com/integrations/setup-fields\n- type: oauth2\n\
  \  name: oauth2 (reserved)\n  evidence: oauth2 is in the contract today; the VoiceOS-brokered login flow ships later\n  status: reserved\n  docs: https://docs.voiceos.com/integrations/reference/manifest\ndocs: https://docs.voiceos.com/integrations/setup-fields\n"
source_yaml_url: https://artifacts.apis.io/voiceos/authentication/voiceos-authentication.yml
summary_line: 3 schemes
tags:
- Voice Assistant
- Dictation
- Speech Recognition
- AI Agents
- MCP
- Productivity
- App Integration
- Privacy
---
