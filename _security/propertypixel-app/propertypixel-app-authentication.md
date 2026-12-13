---
anonymous_access: false
api_key_in: []
api_specs:
- filename: propertypixel-app-account-api-openapi.yml
  format: yaml
  label: PropertyPixel Account API
  slug: propertypixel-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-account-api-openapi.yml
- filename: propertypixel-app-downloads-api-openapi.yml
  format: yaml
  label: PropertyPixel Downloads API
  slug: propertypixel-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-downloads-api-openapi.yml
- filename: propertypixel-app-edit-options-api-openapi.yml
  format: yaml
  label: PropertyPixel Edit options API
  slug: propertypixel-app-edit-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-edit-options-api-openapi.yml
- filename: propertypixel-app-editing-api-openapi.yml
  format: yaml
  label: PropertyPixel Editing API
  slug: propertypixel-app-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-editing-api-openapi.yml
- filename: propertypixel-app-jobs-api-openapi.yml
  format: yaml
  label: PropertyPixel Jobs API
  slug: propertypixel-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-jobs-api-openapi.yml
- filename: propertypixel-app-listing-videos-api-openapi.yml
  format: yaml
  label: PropertyPixel Listing videos API
  slug: propertypixel-app-listing-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-listing-videos-api-openapi.yml
- filename: propertypixel-app-photos-api-openapi.yml
  format: yaml
  label: PropertyPixel Photos API
  slug: propertypixel-app-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-photos-api-openapi.yml
- filename: propertypixel-app-projects-api-openapi.yml
  format: yaml
  label: PropertyPixel Projects API
  slug: propertypixel-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-projects-api-openapi.yml
- filename: propertypixel-app-quotes-api-openapi.yml
  format: yaml
  label: PropertyPixel Quotes API
  slug: propertypixel-app-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-quotes-api-openapi.yml
- filename: propertypixel-app-recommendations-api-openapi.yml
  format: yaml
  label: PropertyPixel Recommendations API
  slug: propertypixel-app-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-recommendations-api-openapi.yml
- filename: propertypixel-app-uploads-api-openapi.yml
  format: yaml
  label: PropertyPixel Uploads API
  slug: propertypixel-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-uploads-api-openapi.yml
auth_types: []
description: Authentication methods for PropertyPixel
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PropertyPixel Authentication
name_suffix: Authentication
oauth_flows: []
overview: PropertyPixel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PropertyPixel
provider_slug: propertypixel-app
scheme_count: 1
schemes:
- evidence: 'ChatGPT, Claude and other MCP clients use OAuth 2.1 with PKCE. You don''t set anything up: the client registers itself, opens the PropertyPixel sign-in page, and you choose a workspace and access level on the consent screen.'
  flows:
  - authorization_code
  name: OAuth 2.1
  type: oauth2
slug: propertypixel-app-authentication
source_filename: propertypixel-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.propertypixel.app/docs/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.propertypixel.app/docs/authentication\nsources:\n- https://docs.propertypixel.app/docs/authentication\n- https://docs.propertypixel.app/docs/quickstart/chatgpt\n- https://docs.propertypixel.app/docs/quickstart/claude\n- https://docs.propertypixel.app/docs/quickstart/rest\ndescription: Authentication methods for PropertyPixel\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'ChatGPT, Claude and other MCP clients use OAuth 2.1 with PKCE. You don''t set anything up: the client registers itself, opens the\n    PropertyPixel sign-in page, and you choose a workspace and access level on the consent screen.'\n  flows:\n  - authorization_code\ndocs: https://docs.propertypixel.app/docs/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/propertypixel-app/authentication/propertypixel-app-authentication.yml
summary_line: 1 scheme
tags:
- Real Estate
- Artificial Intelligence
- Photo Editing
- Virtual Staging
- Marketing
---
