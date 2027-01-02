---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes as published on the Prestatech API collection page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prestatech Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prestatech declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Prestatech
provider_slug: prestatech
scheme_count: 2
schemes:
- evidence: 'Before sending requests, set up the following collection variables: `client_id`, `client_secret`, and `subscription-key`.'
  header: Ocp-Apim-Subscription-Key
  location: header
  name: subscription-key
  type: apiKey
- evidence: Use the "Auth Token" request to authenticate with `client_id`/`client_secret` and populate the `token` variable with the resulting access token.
  header: Authorization
  how_to_obtain: Obtain via an Auth Token request using client_id and client_secret.
  location: header
  name: Bearer token
  type: http-bearer
slug: prestatech-authentication
source_filename: prestatech-authentication.yml
source_heading: Authentication Profile
source_url: https://api-doc.prestatech.com/api/blob-image/openapi/v1.6.9/api-references/getting-started-guides/prestatech-platform-api-client.postman_collection.json
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api-doc.prestatech.com/api/blob-image/openapi/v1.6.9/api-references/getting-started-guides/prestatech-platform-api-client.postman_collection.json\nsources:\n- https://api-doc.prestatech.com/api/blob-image/openapi/v1.6.9/api-references/getting-started-guides/prestatech-platform-api-client.postman_collection.json\ndescription: Authentication schemes as published on the Prestatech API collection page.\nschemes:\n- type: apiKey\n  name: subscription-key\n  evidence: 'Before sending requests, set up the following collection variables: `client_id`, `client_secret`, and `subscription-key`.'\n  location: header\n  header: Ocp-Apim-Subscription-Key\n- type: http-bearer\n  name: Bearer token\n  evidence: Use the \"Auth Token\" request to authenticate with `client_id`/`client_secret` and populate the `token` variable with the resulting\n    access token.\n  location: header\n  header:\
  \ Authorization\n  how_to_obtain: Obtain via an Auth Token request using client_id and client_secret.\ndocs: https://api-doc.prestatech.com/api/blob-image/openapi/v1.6.9/api-references/getting-started-guides/prestatech-platform-api-client.postman_collection.json\n"
source_yaml_url: https://artifacts.apis.io/prestatech/authentication/prestatech-authentication.yml
summary_line: 2 schemes
tags:
- Fintech
- Credit Scoring
- Artificial Intelligence
- Banking Analytics
- Cash Flow
- Company
---
