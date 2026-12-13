---
anonymous_access: false
api_key_in: []
api_specs:
- filename: oracle-retail-fulfillment-api-openapi.yml
  format: yaml
  label: Oracle Retail Fulfillment API
  slug: oracle-retail-fulfillment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-fulfillment-api-openapi.yml
- filename: oracle-retail-inventory-api-openapi.yml
  format: yaml
  label: Oracle Retail Inventory API
  slug: oracle-retail-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-inventory-api-openapi.yml
- filename: oracle-retail-items-api-openapi.yml
  format: yaml
  label: Oracle Retail Items API
  slug: oracle-retail-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-items-api-openapi.yml
- filename: oracle-retail-orders-api-openapi.yml
  format: yaml
  label: Oracle Retail Orders API
  slug: oracle-retail-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-orders-api-openapi.yml
- filename: oracle-retail-returns-api-openapi.yml
  format: yaml
  label: Oracle Retail Returns API
  slug: oracle-retail-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-returns-api-openapi.yml
- filename: oracle-retail-suppliers-api-openapi.yml
  format: yaml
  label: Oracle Retail Suppliers API
  slug: oracle-retail-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-suppliers-api-openapi.yml
- filename: oracle-retail-purchase-orders-api-openapi.yml
  format: yaml
  label: Oracle Retail Purchase Orders API
  slug: oracle-retail-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-retail/openapi/oracle-retail-purchase-orders-api-openapi.yml
auth_types:
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Oracle Retail Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Oracle Retail secures its APIs with oauth2 and http across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Oracle Retail
provider_slug: oracle-retail
scheme_count: 2
schemes:
- bearer: true
  evidence: Merchandising cloud services REST Services now supports OAuth 2.0. To invoke these services, you need to obtain and access token and use it as a bearer token.
  flows:
  - flow: clientCredentials
    note: Token URL and scope are per customer environment; OAuth Client App is generated in the Retail Home UI.
    scope: <Customer Environment Specific Scope>
    tokenUrl: https://<IDCS_BASE_URL>/oauth2/v1/token
  name: oauth2
  type: oauth2
- evidence: Basic Authentication access is no longer supported for these services. Allocation Cloud Service will still use Basic Authentication with this release.
  name: basic
  scheme: basic
  status: retired-for-merchandising
  type: http
slug: oracle-retail-authentication
source_filename: oracle-retail-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://docs.oracle.com/en/industries/retail/retail-merchandising-foundation-cloud/latest/rmsob/restful-web-services.htm\nsummary:\n  types:\n  - oauth2\n  - http\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://<IDCS_BASE_URL>/oauth2/v1/token\n    scope: <Customer Environment Specific Scope>\n    note: Token URL and scope are per customer environment; OAuth Client App is generated in the Retail Home UI.\n  bearer: true\n  evidence: Merchandising cloud services REST Services now supports OAuth 2.0. To invoke these services, you need to obtain\n    and access token and use it as a bearer token.\n- name: basic\n  type: http\n  scheme: basic\n  status: retired-for-merchandising\n  evidence: Basic Authentication access is no longer supported for these services. Allocation Cloud Service will still use\n    Basic Authentication with this\
  \ release.\ndocs: https://docs.oracle.com/en/industries/retail/retail-merchandising-foundation-cloud/latest/rmsob/restful-web-services.htm\ntoken_lifetime_text: The token is generally valid for 1 hour.\nnote: Prior derived version took tokenUrl https://identity.oraclecloud.com/oauth2/v1/token from openapi/_original specs of\n  unrecorded provenance; the docs state a per-customer IDCS base URL instead.\n"
source_yaml_url: https://artifacts.apis.io/oracle-retail/authentication/oracle-retail-authentication.yml
summary_line: oauth2/http · 2 schemes
tags:
- Retail
- Merchandising
- Order Management
- Pricing
- Inventory
- Point-of-Sale
- Omnichannel
- Oracle
---
