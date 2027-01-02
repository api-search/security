---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PowForge Authentication
name_suffix: Authentication
oauth_flows: []
overview: PowForge declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PowForge
provider_slug: powforge-dev
scheme_count: 3
schemes:
- description: The CAPTCHA and identity endpoints take no API key or account. The CAPTCHA page states "No keys to rotate, no quota to manage."
  name: none
  type: none
- description: Optional payment-based access. The captcha-mcp README states the paid tier costs 3 sats over Lightning via L402 (RFC 7235 + bolt11 invoice in WWW-Authenticate).
  docs: https://github.com/zekebuilds-lab/captcha-mcp#readme
  name: L402
  scheme: L402
  type: http
- description: Solving a challenge (GET /api/challenge then POST /api/verify) returns a signed token; the server validates signature, expiry (5 min) and one-time-use via POST /api/token/verify or the verifyToken helper in @powforge/captcha/verify.
  docs: https://powforge.dev/captcha/
  name: PowForge proof-of-work token
  type: bearer-token
slug: powforge-dev-authentication
source_filename: powforge-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://powforge.dev/captcha/\ndocs: https://github.com/zekebuilds-lab/captcha-mcp#readme\nschemes:\n- name: none\n  type: none\n  description: The CAPTCHA and identity endpoints take no API key or account. The CAPTCHA page states \"No keys to rotate, no quota to manage.\"\n- name: L402\n  type: http\n  scheme: L402\n  description: Optional payment-based access. The captcha-mcp README states the paid tier costs 3 sats over Lightning via L402 (RFC 7235 + bolt11 invoice in WWW-Authenticate).\n  docs: https://github.com/zekebuilds-lab/captcha-mcp#readme\n- name: PowForge proof-of-work token\n  type: bearer-token\n  description: Solving a challenge (GET /api/challenge then POST /api/verify) returns a signed token; the server validates signature, expiry (5 min) and one-time-use via POST /api/token/verify or the verifyToken helper in @powforge/captcha/verify.\n  docs: https://powforge.dev/captcha/\n"
source_yaml_url: https://artifacts.apis.io/powforge-dev/authentication/powforge-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Bot Protection
- CAPTCHA
- Proof of Work
- Anti-Spam
- Lightning Network
- Nostr
- Decentralized Identity
- MCP
- AI Agents
---
