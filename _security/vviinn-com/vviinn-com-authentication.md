---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vviinn-com-alpha-api-openapi.yml
  format: yaml
  label: vviinn Alpha API
  slug: vviinn-com-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-alpha-api-openapi.yml
- filename: vviinn-com-mcp-api-openapi.yml
  format: yaml
  label: vviinn MCP API
  slug: vviinn-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-mcp-api-openapi.yml
- filename: vviinn-com-product-management-api-openapi.yml
  format: yaml
  label: vviinn Product Management API
  slug: vviinn-com-product-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-product-management-api-openapi.yml
- filename: vviinn-com-services-api-openapi.yml
  format: yaml
  label: vviinn Services API
  slug: vviinn-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-services-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: vviinn Authentication
name_suffix: Authentication
oauth_flows: []
overview: vviinn secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: vviinn
provider_slug: vviinn-com
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'This kind of token is used to authenticate read-only requests to the API.

    Each token belongs to a specific site and is valid until explicitly revoked.

    This token can be safely used in the browser, because it does not grant access to sensitive information.


    You can find your site''s read-only token in the site settings.'
  name: read-only-token
  scheme: bearer
  sources:
  - openapi/vviinn-com-openapi.yaml
  type: http
- description: 'This set of credentials makes it possible to read potentially sensitive information from the API;

    it also allows to modify the site.

    There it is important to keep these credentials secret, e.g., by using them only on the server side.


    You can find your site''s credentials in the site settings.'
  name: site-credentials
  scheme: basic
  sources:
  - openapi/vviinn-com-openapi.yaml
  type: http
slug: vviinn-com-authentication
source_filename: vviinn-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vviinn-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: read-only-token\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: |-\n    This kind of token is used to authenticate read-only requests to the API.\n    Each token belongs to a specific site and is valid until explicitly revoked.\n    This token can be safely used in the browser, because it does not grant access to sensitive information.\n\n    You can find your site's read-only token in the site settings.\n  sources:\n  - openapi/vviinn-com-openapi.yaml\n- name: site-credentials\n  type: http\n  scheme: basic\n  description: |-\n    This set of credentials makes it possible to read potentially sensitive information from the API;\n    it also allows to modify the site.\n    There it is important to keep these credentials secret, e.g., by using them only on the server side.\n\n    You can find your site's credentials in the site\
  \ settings.\n  sources:\n  - openapi/vviinn-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/vviinn-com/authentication/vviinn-com-authentication.yml
summary_line: http · 2 schemes
tags:
- Commerce
- Search
- Discovery
- Artificial Intelligence
- Product Data
- Semantic
- Visual Search
---
