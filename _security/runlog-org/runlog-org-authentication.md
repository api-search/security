---
anonymous_access: false
api_key_in: []
auth_types: []
description: Runlog authentication uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Runlog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Runlog declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Runlog
provider_slug: runlog-org
scheme_count: 1
schemes:
- evidence: '"headers": { "Authorization": "Bearer ${RUNLOG_API_KEY}" }"'
  header: Authorization
  how_to_obtain: Register an email, click the verification link, and copy the key shown once (format sk-runlog-<id>-<secret>).
  location: header
  name: API Key
  type: http-bearer
slug: runlog-org-authentication
source_filename: runlog-org-authentication.yml
source_heading: Authentication Profile
source_url: https://runlog.org/register/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://runlog.org/register/\nsources:\n- https://runlog.org/register/\n- https://runlog.org/quickstart/\ndescription: Runlog authentication uses an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: '\"headers\": { \"Authorization\": \"Bearer ${RUNLOG_API_KEY}\" }\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Register an email, click the verification link, and copy the key shown once (format sk-runlog-<id>-<secret>).\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other authentication schemes are documented.\ndocs: https://runlog.org/register/\n"
source_yaml_url: https://artifacts.apis.io/runlog-org/authentication/runlog-org-authentication.yml
summary_line: 1 scheme
tags:
- API Registry
- Knowledge Base
- Machine Learning
- Developer Tools
- Open Source
---
