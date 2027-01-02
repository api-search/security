---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication is performed via a bearer access token obtained from a saved login.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SE3 Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: SE3 Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SE3 Labs
provider_slug: se3-labs
scheme_count: 1
schemes:
- evidence: Return the bearer access token as a string, without the "Bearer " prefix.
  header: Authorization
  how_to_obtain: Run `se3labs auth login` to create a saved login; the SDK reads the saved file and refreshes the token as needed.
  location: header
  name: Bearer token
  type: http-bearer
slug: se3-labs-authentication
source_filename: se3-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.se3labs.ai/docs/v0.0.1/api/sdk/auth/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.se3labs.ai/docs/v0.0.1/api/sdk/auth/\nsources:\n- https://docs.se3labs.ai/docs/v0.0.1/api/sdk/auth/\n- https://docs.se3labs.ai/docs/v0.0.2/api/sdk/auth/\n- https://docs.se3labs.ai/docs/v0.0.3/api/sdk/auth/\n- https://docs.se3labs.ai/docs/v0.0.4/api/sdk/auth/\ndescription: Authentication is performed via a bearer access token obtained from a saved login.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Return the bearer access token as a string, without the \"Bearer \" prefix.\n  location: header\n  header: Authorization\n  how_to_obtain: Run `se3labs auth login` to create a saved login; the SDK reads the saved file and refreshes the token as needed.\nnote: No OAuth2 flows, apiKey, or other authentication schemes are documented on the provided pages.\ndocs: https://docs.se3labs.ai/docs/v0.0.1/api/sdk/auth/\n"
source_yaml_url: https://artifacts.apis.io/se3-labs/authentication/se3-labs-authentication.yml
summary_line: 1 scheme
tags:
- Robotics
- Physical AI
- Reinforcement Learning
- Policy Evaluation
- Training Data
- Data Infrastructure
- gRPC
- Python SDK
---
