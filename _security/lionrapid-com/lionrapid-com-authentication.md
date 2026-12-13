---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lionrapid-com-openapi-generated.yml
  format: yaml
  label: Lionrapid API
  slug: lionrapid-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lionrapid-com/openapi/_ae-authored/lionrapid-com-openapi-generated.yml
auth_types: []
description: Lionrapid authenticates API requests using an integration key sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lionrapid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lionrapid declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lionrapid
provider_slug: lionrapid-com
scheme_count: 1
schemes:
- evidence: 'The SDK sends the integration key as an HTTP bearer token. You pass it as `apiKey` in the network repository options and the client adds the `Authorization: Bearer …` header to every request:'
  header: Authorization
  how_to_obtain: Create an integration key in the continuous localization project settings; the key is provided in the platform UI and can be stored as an environment variable.
  location: header
  name: Integration key
  type: http-bearer
slug: lionrapid-com-authentication
source_filename: lionrapid-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lionrapid.com/developers/authentication.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lionrapid.com/developers/authentication.md\nsources:\n- https://docs.lionrapid.com/developers/authentication.md\n- https://docs.lionrapid.com/developers/authentication/\n- https://docs.lionrapid.com/getting-started.md\n- https://docs.lionrapid.com/getting-started/creating-your-account.md\ndescription: Lionrapid authenticates API requests using an integration key sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Integration key\n  evidence: 'The SDK sends the integration key as an HTTP bearer token. You pass it as `apiKey` in the network repository options and the client\n    adds the `Authorization: Bearer …` header to every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an integration key in the continuous localization project settings; the key is provided in the platform UI and can be\n   \
  \ stored as an environment variable.\nnote: No other authentication mechanisms (apiKey, oauth2, http-basic, etc.) are documented.\ndocs: https://docs.lionrapid.com/developers/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/lionrapid-com/authentication/lionrapid-com-authentication.yml
summary_line: 1 scheme
tags:
- Translation
- Localization
- Software-as-a-Service
- EU-hosted
---
