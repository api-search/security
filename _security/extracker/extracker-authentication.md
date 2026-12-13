---
anonymous_access: false
api_key_in: []
api_specs:
- filename: extracker-attachments-api-openapi.yml
  format: yaml
  label: Clearstory Attachments API
  slug: extracker-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-attachments-api-openapi.yml
- filename: extracker-change-notifications-api-openapi.yml
  format: yaml
  label: Clearstory Change Notifications API
  slug: extracker-change-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-change-notifications-api-openapi.yml
- filename: extracker-change-order-requests-api-openapi.yml
  format: yaml
  label: Clearstory Change Order Requests API
  slug: extracker-change-order-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-change-order-requests-api-openapi.yml
- filename: extracker-companies-api-openapi.yml
  format: yaml
  label: Clearstory Companies API
  slug: extracker-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-companies-api-openapi.yml
- filename: extracker-contracts-api-openapi.yml
  format: yaml
  label: Clearstory Contracts API
  slug: extracker-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-contracts-api-openapi.yml
- filename: extracker-customers-api-openapi.yml
  format: yaml
  label: Clearstory Customers API
  slug: extracker-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-customers-api-openapi.yml
- filename: extracker-labels-api-openapi.yml
  format: yaml
  label: Clearstory Labels API
  slug: extracker-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-labels-api-openapi.yml
- filename: extracker-lmeo-rates-api-openapi.yml
  format: yaml
  label: Clearstory LMEO Rates API
  slug: extracker-lmeo-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-lmeo-rates-api-openapi.yml
- filename: extracker-projects-api-openapi.yml
  format: yaml
  label: Clearstory Projects API
  slug: extracker-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-projects-api-openapi.yml
- filename: extracker-reason-categories-api-openapi.yml
  format: yaml
  label: Clearstory Reason Categories API
  slug: extracker-reason-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-reason-categories-api-openapi.yml
- filename: extracker-t-m-tags-api-openapi.yml
  format: yaml
  label: Clearstory T&M Tags API
  slug: extracker-t-m-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-t-m-tags-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Clearstory Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clearstory secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Clearstory
provider_slug: extracker
scheme_count: 1
schemes:
- description: 'The Web API currently uses Basic Auth where the username is the _Key ID_ and password is the _Key Secret._ **These API keys provide access to your data at a company level.**


    There is a limit to the number of API keys a given company can have generated and active at any given time. Keys can be disabled and created again.


    It is important to note the _Secret Key_ value cannot be retrieved again. Sh'
  name: ClearstoryAPIKey
  scheme: basic
  sources:
  - openapi/extracker-openapi.json
  type: http
slug: extracker-authentication
source_filename: extracker-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/extracker-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ClearstoryAPIKey\n  type: http\n  scheme: basic\n  description: |-\n    The Web API currently uses Basic Auth where the username is the _Key ID_ and password is the _Key Secret._ **These API keys provide access to your data at a company level.**\n\n    There is a limit to the number of API keys a given company can have generated and active at any given time. Keys can be disabled and created again.\n\n    It is important to note the _Secret Key_ value cannot be retrieved again. Sh\n  sources:\n  - openapi/extracker-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/extracker/authentication/extracker-authentication.yml
summary_line: http · 1 scheme
tags:
- Construction
- Change Management
- Software
- Artificial Intelligence
- Project Management
---
