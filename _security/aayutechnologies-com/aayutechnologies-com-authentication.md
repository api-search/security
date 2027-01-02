---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aayutechnologies-com-as2-gateway-postman-collection.json
  format: json
  label: AS2 Gateway REST API
  slug: as2-gateway-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/aayutechnologies-com/postman/aayutechnologies-com-as2-gateway-postman-collection.json
- filename: aayutechnologies-com-edi-generator-postman-collection.json
  format: json
  label: EDI Generator REST API
  slug: edi-generator-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/aayutechnologies-com/postman/aayutechnologies-com-edi-generator-postman-collection.json
- filename: aayutechnologies-com-authorization-api-openapi.yml
  format: yaml
  label: Aayu Technologies Authorization API
  slug: aayutechnologies-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-authorization-api-openapi.yml
- filename: aayutechnologies-com-certificate-api-openapi.yml
  format: yaml
  label: Aayu Technologies Certificate API
  slug: aayutechnologies-com-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-certificate-api-openapi.yml
- filename: aayutechnologies-com-inbox-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Inbox Messages API
  slug: aayutechnologies-com-inbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-inbox-messages-api-openapi.yml
- filename: aayutechnologies-com-outbox-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Outbox Messages API
  slug: aayutechnologies-com-outbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-outbox-messages-api-openapi.yml
- filename: aayutechnologies-com-partner-api-openapi.yml
  format: yaml
  label: Aayu Technologies Partner API
  slug: aayutechnologies-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-partner-api-openapi.yml
- filename: aayutechnologies-com-sending-messages-api-openapi.yml
  format: yaml
  label: Aayu Technologies Sending Messages API
  slug: aayutechnologies-com-sending-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-sending-messages-api-openapi.yml
- filename: aayutechnologies-com-station-api-openapi.yml
  format: yaml
  label: Aayu Technologies Station API
  slug: aayutechnologies-com-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aayutechnologies-com/openapi/aayutechnologies-com-station-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Aayu Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aayu Technologies secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Aayu Technologies
provider_slug: aayutechnologies-com
scheme_count: 3
schemes:
- api: MFT Gateway REST API
  description: Auth token retrieved from authorization endpoint or refresh token endpoint
  in: header
  name: TokenAuth
  obtained_via: API tokens (Token ID and Token Secret; up to 10 per account, each assigned Organization Admin, Management, Regular or Read-Only access) or legacy MFT Gateway username and password, exchanged at the authorize operation; RefreshAuthToken renews the session.
  parameter: Authorization
  sources:
  - openapi/aayutechnologies-com-mft-gateway-openapi.yml
  - https://aayutechnologies.com/docs/product/mft-gateway/integrations/rest-api-integration/
  token_secret_shown_once: true
  type: apiKey
- api: AS2 Gateway REST API
  description: JWT obtained from the authorize endpoint with the account email and password; sent as the raw Authorization header value with no Basic/Bearer scheme, valid for about 24 hours as indicated by the expiry field.
  in: header
  name: AS2 Gateway JWT
  parameter: Authorization
  sources:
  - https://aayutechnologies.com/docs/product/as2-gateway/rest-api-integration/
  type: apiKey
- api: EDI Generator REST API
  description: ID token from the authenticate request (tokenID and tokenSecret of an API token created under Developer -> API Tokens, access levels ORG-ADMIN, MANAGEMENT, REGULAR or READ-ONLY), sent in the Authorization header; valid for 1 hour and renewed with the returned refresh token.
  in: header
  name: EDI Generator token
  parameter: Authorization
  sources:
  - https://api-docs.edigenerator.com/
  type: apiKey
slug: aayutechnologies-com-authentication
source_filename: aayutechnologies-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://aayutechnologies.com/docs/product/mft-gateway/integrations/rest-api-integration/\ndocs: https://aayutechnologies.com/docs/product/mft-gateway/integrations/rest-api-integration/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: TokenAuth\n  api: MFT Gateway REST API\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Auth token retrieved from authorization endpoint or refresh token endpoint\n  obtained_via: API tokens (Token ID and Token Secret; up to 10 per account, each\n    assigned Organization Admin, Management, Regular or Read-Only access) or legacy\n    MFT Gateway username and password, exchanged at the authorize operation; RefreshAuthToken\n    renews the session.\n  token_secret_shown_once: true\n  sources:\n  - openapi/aayutechnologies-com-mft-gateway-openapi.yml\n  - https://aayutechnologies.com/docs/product/mft-gateway/integrations/rest-api-integration/\n\
  - name: AS2 Gateway JWT\n  api: AS2 Gateway REST API\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: JWT obtained from the authorize endpoint with the account email and\n    password; sent as the raw Authorization header value with no Basic/Bearer scheme,\n    valid for about 24 hours as indicated by the expiry field.\n  sources:\n  - https://aayutechnologies.com/docs/product/as2-gateway/rest-api-integration/\n- name: EDI Generator token\n  api: EDI Generator REST API\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: ID token from the authenticate request (tokenID and tokenSecret of\n    an API token created under Developer -> API Tokens, access levels ORG-ADMIN, MANAGEMENT,\n    REGULAR or READ-ONLY), sent in the Authorization header; valid for 1 hour and\n    renewed with the returned refresh token.\n  sources:\n  - https://api-docs.edigenerator.com/\ndocs_all:\n- https://aayutechnologies.com/docs/product/mft-gateway/integrations/rest-api-integration/\n\
  - https://aayutechnologies.com/docs/product/as2-gateway/rest-api-integration/\n- https://api-docs.edigenerator.com/\n"
source_yaml_url: https://artifacts.apis.io/aayutechnologies-com/authentication/aayutechnologies-com-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- AS2
- EDI
- Managed File Transfer
- SFTP
- B2B Integration
- File Transfer
- Webhooks
---
