---
anonymous_access: false
api_key_in: []
api_specs:
- filename: renderedai-openapi-generated.yml
  format: yaml
  label: Rendered.ai API
  slug: renderedai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renderedai/openapi/_ae-authored/renderedai-openapi-generated.yml
auth_types: []
description: Authentication methods for Rendered.ai Platform as described in the SDK documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rendered.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rendered.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rendered.ai
provider_slug: renderedai
scheme_count: 1
schemes:
- evidence: You must first generate an API Key in order to log in with it.
  how_to_obtain: Generate an API key via the Rendered.ai UI or by calling `ana.create_api_key(name, expires, organizationId)`; the key is shown once and can be saved for later use.
  location: header
  name: APIKey
  type: apiKey
slug: renderedai-authentication
source_filename: renderedai-authentication.yml
source_heading: Authentication Profile
source_url: https://support.rendered.ai/application-user-guides/quick-start-guide.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://support.rendered.ai/application-user-guides/quick-start-guide.md\nsources:\n- https://support.rendered.ai/application-user-guides/quick-start-guide.md\n- https://support.rendered.ai/application-user-guides/quick-start-guide/terminology.md\n- https://support.rendered.ai/application-user-guides/quick-start-guide/content-codes.md\n- https://support.rendered.ai/application-user-guides/quick-start-guide/getting-started-with-the-sdk.md\ndescription: Authentication methods for Rendered.ai Platform as described in the SDK documentation.\nschemes:\n- type: apiKey\n  name: APIKey\n  evidence: You must first generate an API Key in order to log in with it.\n  location: header\n  how_to_obtain: Generate an API key via the Rendered.ai UI or by calling `ana.create_api_key(name, expires, organizationId)`; the key is shown\n    once and can be saved for later use.\ndocs: https://support.rendered.ai/application-user-guides/quick-start-guide.md\n"
source_yaml_url: https://artifacts.apis.io/renderedai/authentication/renderedai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Synthetic Data
- Computer Vision
- Artificial Intelligence
- Machine Learning
---
