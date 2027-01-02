---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roboticforce-io-openapi-generated.yml
  format: yaml
  label: RoboticForce Inc. API
  slug: roboticforce-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboticforce-io/openapi/_ae-authored/roboticforce-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Sugar GitHub integration
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: RoboticForce Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: RoboticForce Inc. declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: RoboticForce Inc.
provider_slug: roboticforce-io
scheme_count: 3
schemes:
- evidence: 'Method 1: GitHub CLI (Recommended) Uses your existing gh CLI authentication - easiest if you already use GitHub CLI.'
  how_to_obtain: Authenticate with GitHub using `gh auth login` and verify with `gh auth status`.
  name: GitHub CLI
  type: other
- evidence: 'Method 2: Personal Access Token Uses a GitHub Personal Access Token for authentication.'
  header: Authorization
  how_to_obtain: Generate a new token in GitHub Settings → Developer settings → Personal access tokens with the required scopes.
  location: header
  name: Personal Access Token
  scopes:
  - repo
  - public_repo
  - read:org
  type: apiKey
- evidence: 'Method 3: Auto-Detection Tries GitHub CLI first, falls back to token if CLI isn''t available.'
  how_to_obtain: Sugar will attempt to use the GitHub CLI authentication; if unavailable, it will use a Personal Access Token provided via configuration or the GITHUB_TOKEN environment variable.
  name: Auto-Detection
  type: other
slug: roboticforce-io-authentication
source_filename: roboticforce-io-authentication.yml
source_heading: Authentication Profile
source_url: https://roboticforce.io/sugar/docs/quick-start
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://roboticforce.io/sugar/docs/quick-start\nsources:\n- https://roboticforce.io/sugar/docs/quick-start\n- https://roboticforce.io/sugar/docs/installation\n- https://roboticforce.io/sugar/docs/github-integration\n- https://roboticforce.io/sugar/docs\ndescription: Authentication methods for Sugar GitHub integration\nschemes:\n- type: other\n  name: GitHub CLI\n  evidence: 'Method 1: GitHub CLI (Recommended) Uses your existing gh CLI authentication - easiest if you already use GitHub CLI.'\n  how_to_obtain: Authenticate with GitHub using `gh auth login` and verify with `gh auth status`.\n- type: apiKey\n  name: Personal Access Token\n  evidence: 'Method 2: Personal Access Token Uses a GitHub Personal Access Token for authentication.'\n  location: header\n  header: Authorization\n  scopes:\n  - repo\n  - public_repo\n  - read:org\n  how_to_obtain: Generate a new token in GitHub\
  \ Settings → Developer settings → Personal access tokens with the required scopes.\n- type: other\n  name: Auto-Detection\n  evidence: 'Method 3: Auto-Detection Tries GitHub CLI first, falls back to token if CLI isn''t available.'\n  how_to_obtain: Sugar will attempt to use the GitHub CLI authentication; if unavailable, it will use a Personal Access Token provided via configuration\n    or the GITHUB_TOKEN environment variable.\nnote: No OAuth2 flows are documented for Sugar.\ndocs: https://roboticforce.io/sugar/docs/quick-start\n"
source_yaml_url: https://artifacts.apis.io/roboticforce-io/authentication/roboticforce-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Custom Software
- Artificial Intelligence
- Small Business
- Canada
- Technology
---
