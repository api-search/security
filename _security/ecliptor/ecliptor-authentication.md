---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ecliptor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ecliptor declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ecliptor
provider_slug: ecliptor
scheme_count: 1
schemes:
- also_sent_in_body: api_key
  evidence: 'ecliptor/ecliptor.py line 18 — "Authorization": f"Bearer {self.api_key}"'
  format: Bearer <api_key>
  header: Authorization
  in: header
  name: bearerApiKey
  scheme: bearer
  type: http
slug: ecliptor-authentication
source_filename: ecliptor-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: https://files.pythonhosted.org/packages/2f/a7/d6e31166826023d98bd23ed37f04e02002d60803914023342d860edbcf20/ecliptor-0.1.3-py3-none-any.whl\nsummary: >-\n  No authentication documentation is published (no docs host exists). Derived from the source of the\n  first-party Python SDK ecliptor 0.1.3 (PyPI, 2024-09-07): the client takes an api_key and sends it as\n  \"Authorization: Bearer <api_key>\" on a requests session, and also includes \"api_key\" in the JSON body of\n  POST /v1/adapt against https://api.ecliptor.ai. No OAuth, scopes or key-issuance flow is described.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <api_key>\n  evidence: 'ecliptor/ecliptor.py line 18 — \"Authorization\": f\"Bearer {self.api_key}\"' \n  also_sent_in_body: api_key\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/ecliptor/authentication/ecliptor-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Embeddings
- Developer Tools
- Go To Market
- Y Combinator
---
