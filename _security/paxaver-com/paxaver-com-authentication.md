---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes extracted from Paxaver pages
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Paxaver Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paxaver declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Paxaver
provider_slug: paxaver-com
scheme_count: 1
schemes:
- authorize_url: https://paxaver.com/auth/authorize?client_id=paxaver-web-us&redirect_uri=https%3A%2F%2Fpaxaver.com%2Fauth%2Fcallback&response_type=code&scope=openid+profile+email&code_challenge=LqB8LV3v5kSaAQDVFW6EBgoRM9uzIKQglp9LRj9U5-U&code_challenge_method=S256&state=d39a3f98-e3e8-48a3-9818-89bd4466c5d7&nonce=c1946333-720e-4cf8-9f79-45b73699964f&lang=en
  evidence: Sign in to Paxaver
  flows:
  - authorization_code
  scopes:
  - openid
  - profile
  - email
  type: oauth2
slug: paxaver-com-authentication
source_filename: paxaver-com-authentication.yml
source_heading: Authentication Profile
source_url: https://paxaver.com/en/ny/auth/signup
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://paxaver.com/en/ny/auth/signup\nsources:\n- https://paxaver.com/en/ny/auth/signup\n- https://paxaver.com/auth/authorize?client_id=paxaver-web-us&redirect_uri=https%3A%2F%2Fpaxaver.com%2Fauth%2Fcallback&response_type=code&scope=openid+profile+email&code_challenge=LqB8LV3v5kSaAQDVFW6EBgoRM9uzIKQglp9LRj9U5-U&code_challenge_method=S256&state=d39a3f98-e3e8-48a3-9818-89bd4466c5d7&nonce=c1946333-720e-4cf8-9f79-45b73699964f&lang=en\ndescription: Authentication schemes extracted from Paxaver pages\nschemes:\n- type: oauth2\n  evidence: Sign in to Paxaver\n  flows:\n  - authorization_code\n  authorize_url: https://paxaver.com/auth/authorize?client_id=paxaver-web-us&redirect_uri=https%3A%2F%2Fpaxaver.com%2Fauth%2Fcallback&response_type=code&scope=openid+profile+email&code_challenge=LqB8LV3v5kSaAQDVFW6EBgoRM9uzIKQglp9LRj9U5-U&code_challenge_method=S256&state=d39a3f98-e3e8-48a3-9818-89bd4466c5d7&nonce=c1946333-720e-4cf8-9f79-45b73699964f&lang=en\n\
  \  scopes:\n  - openid\n  - profile\n  - email\ndocs: https://paxaver.com/en/ny/auth/signup\n"
source_yaml_url: https://artifacts.apis.io/paxaver-com/authentication/paxaver-com-authentication.yml
summary_line: 1 scheme
tags:
- Education
- Artificial Intelligence
- School Management
- Food Service
- Community
---
