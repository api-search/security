---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MakeVTuber Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakeVTuber declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MakeVTuber
provider_slug: makevtuber-com
scheme_count: 2
schemes:
- description: '"Runtime Offline · No API Key" per /docs/langchain. The three linting tools run locally inside Python, Dify, MCP clients, or CI jobs; they do not call external networks or require credentials.'
  evidence: https://makevtuber.com/docs/langchain
  surface: developer-tools
  type: none
- description: The /pricing page lists a Free tier labelled "5 (Gmail sign-in)" and the llms.txt notes a watermarked preview split is available "in eligible regions on first-time Google sign-in". This is a sign-in method for the browser studio, not an API authentication scheme.
  evidence:
  - https://makevtuber.com/pricing
  - https://makevtuber.com/llms.txt
  provider: Google
  surface: web-studio
  type: oauth-social
slug: makevtuber-com-authentication
source_filename: makevtuber-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://makevtuber.com/docs/langchain\ndocs: https://makevtuber.com/docs/langchain\nsummary: >-\n  MakeVTuber does not publish an authenticated HTTP API. The documented developer\n  surface is three offline, zero-API-key local tools (lint_live2d_manifest,\n  check_symmetry_pairs, score_rig_readiness) packaged for LangChain, Dify and\n  MCP, and the Web Studio is a browser product gated by Google sign-in rather\n  than an API key. No OpenAPI, AsyncAPI, GraphQL, gRPC or WSDL contract was\n  found on makevtuber.com or api.makevtuber.com (NXDOMAIN) at 2026-12-24.\nschemes:\n- type: none\n  surface: developer-tools\n  description: >-\n    \"Runtime Offline · No API Key\" per /docs/langchain. The three linting tools\n    run locally inside Python, Dify, MCP clients, or CI jobs; they do not call\n    external networks or require credentials.\n  evidence: https://makevtuber.com/docs/langchain\n- type: oauth-social\n  surface: web-studio\n\
  \  provider: Google\n  description: >-\n    The /pricing page lists a Free tier labelled \"5 (Gmail sign-in)\" and the\n    llms.txt notes a watermarked preview split is available \"in eligible\n    regions on first-time Google sign-in\". This is a sign-in method for the\n    browser studio, not an API authentication scheme.\n  evidence:\n  - https://makevtuber.com/pricing\n  - https://makevtuber.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/makevtuber-com/authentication/makevtuber-com-authentication.yml
summary_line: 2 schemes
tags:
- VTuber
- PNGTuber
- Live2D
- Character Art
- PSD Layer Splitting
- AI Image Generation
- Streaming Avatars
- OBS
- MCP
---
