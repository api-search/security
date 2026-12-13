---
anonymous_access: false
api_key_in: []
api_specs:
- filename: socialfaktory-com-api-openapi.json
  format: json
  label: SocialFaktory API API
  slug: socialfaktory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialfaktory-com/openapi/_original/socialfaktory-com-api-openapi.json
auth_types: []
description: Authentication is performed using a bearer token placed in the HTTP Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SocialFaktory Authentication
name_suffix: Authentication
oauth_flows: []
overview: SocialFaktory declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SocialFaktory
provider_slug: socialfaktory-com
scheme_count: 1
schemes:
- evidence: In an Authorization header on the server entry. Mint it in your settings, and revoke it in the same place the moment it leaks or a machine leaves your control.
  header: Authorization
  how_to_obtain: Mint a token in your SocialFaktory settings and copy the secret; the token is then sent as a Bearer value in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
slug: socialfaktory-com-authentication
source_filename: socialfaktory-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.socialfaktory.com/blog/can-claude-post-to-linkedin.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.socialfaktory.com/blog/can-claude-post-to-linkedin.md\nsources:\n- https://www.socialfaktory.com/blog/can-claude-post-to-linkedin.md\n- https://www.socialfaktory.com/blog/quick-start-guide.md\n- https://www.socialfaktory.com/blog/openclaw-social-media-automation.md\n- https://www.socialfaktory.com/fr/blog/automatisation-reseaux-sociaux-openclaw.md\ndescription: Authentication is performed using a bearer token placed in the HTTP Authorization header.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: In an Authorization header on the server entry. Mint it in your settings, and revoke it in the same place the moment it leaks or a\n    machine leaves your control.\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a token in your SocialFaktory settings and copy the secret; the token is then sent as a Bearer value in the Authorization\n \
  \   header.\ndocs: https://www.socialfaktory.com/blog/can-claude-post-to-linkedin.md\n"
source_yaml_url: https://artifacts.apis.io/socialfaktory-com/authentication/socialfaktory-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Social Media
- Content Generation
- Video
- Marketing
---
