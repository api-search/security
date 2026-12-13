---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hubject-authentication-api-openapi.yml
  format: yaml
  label: Hubject Authentication API
  slug: hubject-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-authentication-api-openapi.yml
- filename: hubject-cacerts-api-openapi.yml
  format: yaml
  label: Hubject Cacerts API
  slug: hubject-cacerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-cacerts-api-openapi.yml
- filename: hubject-ccp-api-openapi.yml
  format: yaml
  label: Hubject Ccp API
  slug: hubject-ccp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-ccp-api-openapi.yml
- filename: hubject-contract-certificate-pool-controller-api-openapi.yml
  format: yaml
  label: Hubject Contract Certificate Pool Controller API
  slug: hubject-contract-certificate-pool-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-contract-certificate-pool-controller-api-openapi.yml
- filename: hubject-cps-api-openapi.yml
  format: yaml
  label: Hubject Cps API
  slug: hubject-cps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-cps-api-openapi.yml
- filename: hubject-eroamingauthenticationdata-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Authentication Data API
  slug: hubject-eroamingauthenticationdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingauthenticationdata-api-openapi.yml
- filename: hubject-eroamingauthorization-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Authorization API
  slug: hubject-eroamingauthorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingauthorization-api-openapi.yml
- filename: hubject-eroamingchargingnotifications-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Charging Notifications API
  slug: hubject-eroamingchargingnotifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingchargingnotifications-api-openapi.yml
- filename: hubject-eroamingdynamicpricing-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Dynamic Pricing API
  slug: hubject-eroamingdynamicpricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingdynamicpricing-api-openapi.yml
- filename: hubject-eroamingevsedata-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Evse Data API
  slug: hubject-eroamingevsedata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingevsedata-api-openapi.yml
- filename: hubject-eroamingevsestatus-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Evse Status API
  slug: hubject-eroamingevsestatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingevsestatus-api-openapi.yml
- filename: hubject-eroamingreservation-api-openapi.yml
  format: yaml
  label: Hubject E Roaming Reservation API
  slug: hubject-eroamingreservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-eroamingreservation-api-openapi.yml
- filename: hubject-evsenetwork-api-openapi.yml
  format: yaml
  label: Hubject Evsenetwork API
  slug: hubject-evsenetwork-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-evsenetwork-api-openapi.yml
- filename: hubject-mo-api-openapi.yml
  format: yaml
  label: Hubject MO API
  slug: hubject-mo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-mo-api-openapi.yml
- filename: hubject-oem-api-openapi.yml
  format: yaml
  label: Hubject OEM API
  slug: hubject-oem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-oem-api-openapi.yml
- filename: hubject-partner-api-openapi.yml
  format: yaml
  label: Hubject Partner API
  slug: hubject-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-partner-api-openapi.yml
- filename: hubject-premium-api-openapi.yml
  format: yaml
  label: Hubject Premium API
  slug: hubject-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-premium-api-openapi.yml
- filename: hubject-root-api-openapi.yml
  format: yaml
  label: Hubject Root API
  slug: hubject-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-root-api-openapi.yml
- filename: hubject-webhook-api-openapi.yml
  format: yaml
  label: Hubject Webhook API
  slug: hubject-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-webhook-api-openapi.yml
- filename: hubject-well-known-api-openapi.yml
  format: yaml
  label: Hubject .well Known API
  slug: hubject-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubject/openapi/hubject-well-known-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Hubject Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Hubject secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Hubject
provider_slug: hubject
scheme_count: 1
schemes:
- description: OAuth2 is used to grant access to the endpoint.
  flows:
  - flow: authorizationCode
    scopes: 0
  name: MO
  sources:
  - openapi/hubject-opcp-ccp-openapi.json
  - openapi/hubject-opcp-cps-openapi.json
  - openapi/hubject-opcp-est-openapi.json
  - openapi/hubject-opcp-pcp-openapi.json
  - openapi/hubject-opcp-rcp-openapi.json
  type: oauth2
slug: hubject-authentication
source_filename: hubject-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-13'\nmethod: derived\nsource: openapi/hubject-opcp-ccp-openapi.json, openapi/hubject-opcp-cps-openapi.json, openapi/hubject-opcp-est-openapi.json,\n  openapi/hubject-opcp-pcp-openapi.json, openapi/hubject-opcp-rcp-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: MO\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    scopes: 0\n  description: OAuth2 is used to grant access to the endpoint.\n  sources:\n  - openapi/hubject-opcp-ccp-openapi.json\n  - openapi/hubject-opcp-cps-openapi.json\n  - openapi/hubject-opcp-est-openapi.json\n  - openapi/hubject-opcp-pcp-openapi.json\n  - openapi/hubject-opcp-rcp-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/hubject/authentication/hubject-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- E-Mobility
- EV Charging
- Interoperability
---
