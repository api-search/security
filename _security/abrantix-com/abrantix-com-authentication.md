---
anonymous_access: false
api_key_in: []
api_specs:
- filename: abrantix-com-general-api-openapi.yml
  format: yaml
  label: Abrantix General API
  slug: abrantix-com-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abrantix-com/openapi/abrantix-com-general-api-openapi.yml
- filename: abrantix-com-transactions-api-openapi.yml
  format: yaml
  label: Abrantix Transactions API
  slug: abrantix-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abrantix-com/openapi/abrantix-com-transactions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Abrantix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Abrantix secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Abrantix
provider_slug: abrantix-com
scheme_count: 1
schemes:
- description: Basic Authorization header
  name: basic
  notes: ReconHub APIs currently support HTTP Basic authentication (RFC 7617). A ReconHub user with the role API must be created in the ReconHub User Administration for the desired tenant; API users can be assigned to organizational units and only access assigned objects. Users with access to multiple tenants or customers must pass tenantId or customerId as query parameters, otherwise the request fails with 401. TLS 1.2 or higher is required.
  scheme: basic
  sources:
  - openapi/abrantix-com-reconhub-sales-api-openapi.yml
  type: http
slug: abrantix-com-authentication
source_filename: abrantix-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://developers.reconhub.cloud/docs/apis/\nsummary:\n  types:\n  - http\nschemes:\n- name: basic\n  type: http\n  scheme: basic\n  description: Basic Authorization header\n  sources:\n  - openapi/abrantix-com-reconhub-sales-api-openapi.yml\n  notes: ReconHub APIs currently support HTTP Basic authentication (RFC 7617). A ReconHub user with the role API must be created in the ReconHub User Administration for the desired tenant; API users can be assigned to organizational units and only access assigned objects. Users with access to multiple tenants or customers must pass tenantId or customerId as query parameters, otherwise the request fails with 401. TLS 1.2 or higher is required.\ndocs: https://developers.reconhub.cloud/docs/apis/\ncredential_provisioning: API users are created by a ReconHub customer administrator in the ReconHub User Administration; tenantId/customerId values are obtained from ReconHub support.\n"
source_yaml_url: https://artifacts.apis.io/abrantix-com/authentication/abrantix-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Payments
- Payment Reconciliation
- Point of Sale
- Fintech
- PCI DSS
- Switzerland
---
