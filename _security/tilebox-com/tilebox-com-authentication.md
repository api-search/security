---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tilebox-com-openapi-generated.yml
  format: yaml
  label: Tilebox API
  slug: tilebox-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilebox-com/openapi/_ae-authored/tilebox-com-openapi-generated.yml
auth_types: []
description: Authentication uses API keys provided as bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tilebox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tilebox declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tilebox
provider_slug: tilebox-com
scheme_count: 1
schemes:
- evidence: To access the Tilebox API, you must authenticate your requests. This guide explains how authentication works, focusing on API keys used as bearer tokens.
  header: Authorization
  how_to_obtain: Create an API key in the Tilebox Console under Settings → API Keys.
  location: header
  name: API Key
  type: http-bearer
slug: tilebox-com-authentication
source_filename: tilebox-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tilebox.com/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tilebox.com/docs/authentication\nsources:\n- https://tilebox.com/docs/authentication\n- https://tilebox.com/SKILL.md\n- https://tilebox.com/docs/quickstart\ndescription: Authentication uses API keys provided as bearer tokens.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: To access the Tilebox API, you must authenticate your requests. This guide explains how authentication works, focusing on API keys\n    used as bearer tokens.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Tilebox Console under Settings → API Keys.\nnote: Tilebox does not use OAuth2, apiKey query parameters, or other authentication methods according to the provided documentation.\ndocs: https://tilebox.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/tilebox-com/authentication/tilebox-com-authentication.yml
summary_line: 1 scheme
tags:
- Geospatial Data
- Data Catalog
- Workflow Automation
- Cloud Infrastructure
- Satellite Imagery
---
