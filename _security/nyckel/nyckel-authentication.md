---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nyckel-cspreports-api-openapi.yml
  format: yaml
  label: Nyckel Csp Reports API
  slug: nyckel-cspreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-cspreports-api-openapi.yml
- filename: nyckel-fields-api-openapi.yml
  format: yaml
  label: Nyckel Fields API
  slug: nyckel-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-fields-api-openapi.yml
- filename: nyckel-invoke-api-openapi.yml
  format: yaml
  label: Nyckel Invoke API
  slug: nyckel-invoke-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-invoke-api-openapi.yml
- filename: nyckel-labels-api-openapi.yml
  format: yaml
  label: Nyckel Labels API
  slug: nyckel-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-labels-api-openapi.yml
- filename: nyckel-samples-api-openapi.yml
  format: yaml
  label: Nyckel Samples API
  slug: nyckel-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-samples-api-openapi.yml
- filename: nyckel-trainerstream-api-openapi.yml
  format: yaml
  label: Nyckel Trainer Stream API
  slug: nyckel-trainerstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-trainerstream-api-openapi.yml
- filename: nyckel-v1functions-api-openapi.yml
  format: yaml
  label: Nyckel V1Functions API
  slug: nyckel-v1functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-v1functions-api-openapi.yml
- filename: nyckel-v1functionsummaries-api-openapi.yml
  format: yaml
  label: Nyckel V1Function Summaries API
  slug: nyckel-v1functionsummaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-v1functionsummaries-api-openapi.yml
- filename: nyckel-v1search-api-openapi.yml
  format: yaml
  label: Nyckel V1Search API
  slug: nyckel-v1search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyckel/openapi/nyckel-v1search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nyckel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nyckel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nyckel
provider_slug: nyckel
scheme_count: 1
schemes:
- credentials: account-wide client_id and client_secret, shown in the Access Management section of the Nyckel account and on the Integrate tab of any Function
  flow: clientCredentials
  header: 'Authorization: Bearer <accessToken>'
  name: oauth2ClientCredentials
  quote: Every request to the Nyckel API must be authenticated with a JWT access token sent in the Authorization header
  tokenUrl: https://www.nyckel.com/connect/token
  token_format: JWT
  token_lifetime_seconds: 3600
  type: oauth2
slug: nyckel-authentication
source_filename: nyckel-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.nyckel.com/docs/api/overview/authentication/\ndocs: https://www.nyckel.com/docs/api/overview/authentication/\nschemes:\n- name: oauth2ClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://www.nyckel.com/connect/token\n  token_format: JWT\n  header: 'Authorization: Bearer <accessToken>'\n  token_lifetime_seconds: 3600\n  credentials: account-wide client_id and client_secret, shown in the Access Management section of the Nyckel account and on the Integrate tab of any Function\n  quote: Every request to the Nyckel API must be authenticated with a JWT access token sent in the Authorization header\nscopes: []\nnote: The published OpenAPI (openapi/v1.json) declares no securitySchemes; this profile comes from the docs. The docs say \"The connect/token endpoint lives outside the /v1/ API surface and is not part of this reference.\" Tokens \"expire after one hour\". No OAuth scopes are documented,\
  \ so no scopes/ artifact was written. The token endpoint was not called.\n"
source_yaml_url: https://artifacts.apis.io/nyckel/authentication/nyckel-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Machine Learning
- Artificial Intelligence
- Image Classification
- Text Classification
- Object Detection
- Computer Vision
- Similarity Search
---
