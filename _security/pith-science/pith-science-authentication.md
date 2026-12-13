---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods described on the login page.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pith Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pith declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Pith
provider_slug: pith-science
scheme_count: 3
schemes:
- evidence: Email No password. We email you a six-digit code.
  name: Email code
  type: other
- evidence: Or continue with ORCID
  name: ORCID
  type: other
- evidence: Apple
  name: Apple
  type: other
slug: pith-science-authentication
source_filename: pith-science-authentication.yml
source_heading: Authentication Profile
source_url: https://pith.science/auth/login
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pith.science/auth/login\nsources:\n- https://pith.science/auth/login\ndescription: Authentication methods described on the login page.\nschemes:\n- type: other\n  name: Email code\n  evidence: Email No password. We email you a six-digit code.\n- type: other\n  name: ORCID\n  evidence: Or continue with ORCID\n- type: other\n  name: Apple\n  evidence: Apple\ndocs: https://pith.science/auth/login\n"
source_yaml_url: https://artifacts.apis.io/pith-science/authentication/pith-science-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Science
- Research
- Reviews
- Open Source
---
