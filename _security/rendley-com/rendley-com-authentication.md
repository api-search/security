---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rendley-com-ai-api-openapi.yml
  format: yaml
  label: Rendley AI API
  slug: rendley-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-ai-api-openapi.yml
- filename: rendley-com-brand-kit-api-openapi.yml
  format: yaml
  label: Rendley Brand Kit API
  slug: rendley-com-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-brand-kit-api-openapi.yml
- filename: rendley-com-exports-api-openapi.yml
  format: yaml
  label: Rendley Exports API
  slug: rendley-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-exports-api-openapi.yml
- filename: rendley-com-jobs-api-openapi.yml
  format: yaml
  label: Rendley Jobs API
  slug: rendley-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-jobs-api-openapi.yml
- filename: rendley-com-library-api-openapi.yml
  format: yaml
  label: Rendley Library API
  slug: rendley-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-library-api-openapi.yml
- filename: rendley-com-projects-api-openapi.yml
  format: yaml
  label: Rendley Projects API
  slug: rendley-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-projects-api-openapi.yml
- filename: rendley-com-social-api-openapi.yml
  format: yaml
  label: Rendley Social API
  slug: rendley-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-social-api-openapi.yml
- filename: rendley-com-templates-api-openapi.yml
  format: yaml
  label: Rendley Templates API
  slug: rendley-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-templates-api-openapi.yml
- filename: rendley-com-uploads-api-openapi.yml
  format: yaml
  label: Rendley Uploads API
  slug: rendley-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-uploads-api-openapi.yml
- filename: rendley-com-users-api-openapi.yml
  format: yaml
  label: Rendley Users API
  slug: rendley-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-users-api-openapi.yml
- filename: rendley-com-workspaces-api-openapi.yml
  format: yaml
  label: Rendley Workspaces API
  slug: rendley-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-workspaces-api-openapi.yml
auth_types: []
description: Rendley authenticates API requests using a bearer API key sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rendley Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rendley declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rendley
provider_slug: rendley-com
scheme_count: 2
schemes:
- evidence: The API authenticates with a bearer API key. Send it in the `Authorization` header on every authenticated request.
  header: Authorization
  how_to_obtain: Create an API key in Settings → API Keys, copy the full key shown once, and store it securely.
  location: header
  name: Bearer
  type: http-bearer
- evidence: Send it in the `Authorization` header on both endpoints.
  header: Authorization
  how_to_obtain: Create a Connect key in Settings → Connect (or Settings → API → Create key → Connect), copy the full key shown once, and store it securely.
  location: header
  name: Bearer (Connect key)
  type: http-bearer
slug: rendley-com-authentication
source_filename: rendley-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rendley.com/api/authentication.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rendley.com/api/authentication.md\nsources:\n- https://docs.rendley.com/api/authentication.md\n- https://docs.rendley.com/mcp/authentication.md\n- https://docs.rendley.com/connect/authentication.md\n- https://docs.rendley.com/api/authentication/\ndescription: Rendley authenticates API requests using a bearer API key sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The API authenticates with a bearer API key. Send it in the `Authorization` header on every authenticated request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API Keys, copy the full key shown once, and store it securely.\n- type: http-bearer\n  name: Bearer (Connect key)\n  evidence: Send it in the `Authorization` header on both endpoints.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a\
  \ Connect key in Settings → Connect (or Settings → API → Create key → Connect), copy the full key shown once, and store\n    it securely.\nnote: No OAuth2 flows are described for Rendley; authentication is solely via bearer tokens.\ndocs: https://docs.rendley.com/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rendley-com/authentication/rendley-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Automation
- Artificial Intelligence
- Platform
---
