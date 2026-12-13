---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: runonflux-com-apps-api-openapi.yml
  format: yaml
  label: Flux Apps API
  slug: runonflux-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-apps-api-openapi.yml
- filename: runonflux-com-arcaneos-api-openapi.yml
  format: yaml
  label: Flux Arcane OS API
  slug: runonflux-com-arcaneos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-arcaneos-api-openapi.yml
- filename: runonflux-com-authentication-api-openapi.yml
  format: yaml
  label: Flux Authentication API
  slug: runonflux-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-authentication-api-openapi.yml
- filename: runonflux-com-backup-restore-api-openapi.yml
  format: yaml
  label: Flux Backup/Restore API
  slug: runonflux-com-backup-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-backup-restore-api-openapi.yml
- filename: runonflux-com-benchmark-api-openapi.yml
  format: yaml
  label: Flux Benchmark API
  slug: runonflux-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-benchmark-api-openapi.yml
- filename: runonflux-com-daemon-api-openapi.yml
  format: yaml
  label: Flux Daemon API
  slug: runonflux-com-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-daemon-api-openapi.yml
- filename: runonflux-com-explorer-api-openapi.yml
  format: yaml
  label: Flux Explorer API
  slug: runonflux-com-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-explorer-api-openapi.yml
- filename: runonflux-com-flux-api-openapi.yml
  format: yaml
  label: Flux Flux API
  slug: runonflux-com-flux-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-flux-api-openapi.yml
- filename: runonflux-com-fluxshare-api-openapi.yml
  format: yaml
  label: Flux Fluxshare API
  slug: runonflux-com-fluxshare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-fluxshare-api-openapi.yml
- filename: runonflux-com-id-api-openapi.yml
  format: yaml
  label: Flux ID API
  slug: runonflux-com-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-id-api-openapi.yml
- filename: runonflux-com-ioutils-api-openapi.yml
  format: yaml
  label: Flux IO Utils API
  slug: runonflux-com-ioutils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-ioutils-api-openapi.yml
- filename: runonflux-com-payments-api-openapi.yml
  format: yaml
  label: Flux Payments API
  slug: runonflux-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-payments-api-openapi.yml
- filename: runonflux-com-syncthing-api-openapi.yml
  format: yaml
  label: Flux Syncthing API
  slug: runonflux-com-syncthing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-syncthing-api-openapi.yml
- filename: runonflux-com-volume-browser-api-openapi.yml
  format: yaml
  label: Flux Volume Browser API
  slug: runonflux-com-volume-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runonflux-com/openapi/runonflux-com-volume-browser-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Flux Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flux secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Flux
provider_slug: runonflux-com
scheme_count: 1
schemes:
- description: 'FluxID (formerly ZelID) is an authentication system based on Bitcoin message signing and Ethereum personal sign. The header keeps its original name, `zelidauth`: a query string of zelid, signature and loginPhrase (see Authentication Workflows for how to obtain one). An example of a header is `zelid=1CbErtneaX2QVyUfwU7JGB7VzvPgrgc3uC&signature=%2BZB3oSrsw6XkBxxlbwk33LEBJYvqtbMIm2kL9JzuoXMC6pSZd0lBH'
  in: header
  name: FluxID
  parameter: zelidauth
  sources:
  - openapi/runonflux-com-openapi.yaml
  type: apiKey
slug: runonflux-com-authentication
source_filename: runonflux-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/runonflux-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: FluxID\n  type: apiKey\n  in: header\n  parameter: zelidauth\n  description: 'FluxID (formerly ZelID) is an authentication system based on Bitcoin message\n    signing and Ethereum personal sign. The header keeps its original name, `zelidauth`: a query\n    string of zelid, signature and loginPhrase (see Authentication Workflows for how to obtain\n    one). An example of a header is `zelid=1CbErtneaX2QVyUfwU7JGB7VzvPgrgc3uC&signature=%2BZB3oSrsw6XkBxxlbwk33LEBJYvqtbMIm2kL9JzuoXMC6pSZd0lBH'\n  sources:\n  - openapi/runonflux-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/runonflux-com/authentication/runonflux-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Decentralized
- Cloud Computing
- Web3
- Infrastructure
- Open Source
---
