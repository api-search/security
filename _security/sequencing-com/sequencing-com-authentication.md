---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sequencing.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sequencing.com declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sequencing.com
provider_slug: sequencing-com
scheme_count: 3
schemes:
- applies_to: Sequencing endpoints (e.g. POST https://api.sequencing.com/v1/TpUpdateExternalJob)
  description: All Sequencing endpoints expect apiKey URL query parameter to be passed. Its value is acquired from the call to 1.1.1 endpoint.
  in: query
  name: sequencingAuthenticationToken (query apiKey)
  parameter: apiKey
  type: apiKey
- applies_to: GET https://data.sequencing.com/File/Download (integration - https://jedi-data.sequencing.com/File/Download)
  description: Token provided by Sequencing on the authorization phase.
  in: header
  name: Authorization token (data host)
  parameter: Authorization
  scheme: bearer
  type: http
- applies_to: The partner's own job submission / job results endpoints, called by Sequencing
  description: Value of this header must contain "Bearer " concatenated with the token that was sent to Sequencing in a reply to authentication request as per Section 1.1.1.
  in: header
  name: Partner endpoint bearer token (inbound to partner)
  parameter: Authorization
  scheme: bearer
  type: http
slug: sequencing-com-authentication
source_filename: sequencing-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://sequencing.com/developer-documentation/api-guides/app-market-api\ndocs: https://sequencing.com/developer-documentation/api-guides/app-market-api\nschemes:\n- name: sequencingAuthenticationToken (query apiKey)\n  type: apiKey\n  in: query\n  parameter: apiKey\n  applies_to: Sequencing endpoints (e.g. POST https://api.sequencing.com/v1/TpUpdateExternalJob)\n  description: All Sequencing endpoints expect apiKey URL query parameter to be passed. Its value is acquired from the call to 1.1.1 endpoint.\n- name: Authorization token (data host)\n  type: http\n  scheme: bearer\n  in: header\n  parameter: Authorization\n  applies_to: GET https://data.sequencing.com/File/Download (integration - https://jedi-data.sequencing.com/File/Download)\n  description: Token provided by Sequencing on the authorization phase.\n- name: Partner endpoint bearer token (inbound to partner)\n  type: http\n  scheme: bearer\n  in: header\n  parameter:\
  \ Authorization\n  applies_to: The partner's own job submission / job results endpoints, called by Sequencing\n  description: Value of this header must contain \"Bearer \" concatenated with the token that was sent to Sequencing in a reply to authentication request as per Section 1.1.1.\ncredential_issuance: Tokens are issued only to Registered Developers; the guide says \"Please contact Support to become a Registered Developer and obtain an active Authorization Token.\"\noauth2: false\nnote: Credential exchange is a bilateral handshake defined by section 1.1.1 of the guide, not OAuth. Authentication endpoints were read from the docs only, never called.\n"
source_yaml_url: https://artifacts.apis.io/sequencing-com/authentication/sequencing-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Genomics
- DNA Sequencing
- Whole Genome Sequencing
- Health
- Bioinformatics
- Marketplace
---
