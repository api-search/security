---
anonymous_access: false
api_key_in: []
api_specs:
- filename: url2image-com-openapi-generated.yml
  format: yaml
  label: url2image API
  slug: url2image-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2image-com/openapi/_ae-authored/url2image-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: url2image Authentication
name_suffix: Authentication
oauth_flows: []
overview: url2image declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: url2image
provider_slug: url2image-com
scheme_count: 2
schemes:
- description: Anonymous OAuth client credentials flow
  flows:
    clientCredentials:
      scopes:
        credits:purchase: Purchase credits
        screenshots:read: Read screenshots
        screenshots:write: Write screenshots
      tokenUrl: https://url2image.com/oauth/token
  type: oauth2
- description: Bearer token or API key
  in: header
  name: Authorization
  type: apiKey
slug: url2image-com-authentication
source_filename: url2image-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: searched\nsource: https://url2image.com/auth.md\nschemes:\n  - type: oauth2\n    flows:\n      clientCredentials:\n        tokenUrl: https://url2image.com/oauth/token\n        scopes:\n          screenshots:write: \"Write screenshots\"\n          screenshots:read: \"Read screenshots\"\n          credits:purchase: \"Purchase credits\"\n    description: \"Anonymous OAuth client credentials flow\"\n  - type: apiKey\n    in: header\n    name: Authorization\n    description: \"Bearer token or API key\"\n"
source_yaml_url: https://artifacts.apis.io/url2image-com/authentication/url2image-com-authentication.yml
summary_line: 2 schemes
tags:
- Screenshots
- Automation
- Web
- Developers
---
