---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spring-in-africa-airtime-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Airtime API
  slug: spring-in-africa-airtime-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-airtime-api-api-openapi.yml
- filename: spring-in-africa-cards-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Cards API
  slug: spring-in-africa-cards-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-cards-api-api-openapi.yml
- filename: spring-in-africa-payouts-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Payouts API
  slug: spring-in-africa-payouts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-payouts-api-api-openapi.yml
- filename: spring-in-africa-self-api-openapi.yml
  format: yaml
  label: Spring in Africa Self API
  slug: spring-in-africa-self-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-self-api-openapi.yml
- filename: spring-in-africa-wallets-api-api-openapi.yml
  format: yaml
  label: Spring in Africa Wallets API
  slug: spring-in-africa-wallets-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-in-africa/openapi/spring-in-africa-wallets-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Spring in Africa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spring in Africa secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Spring in Africa
provider_slug: spring-in-africa
scheme_count: 1
schemes:
- description: The docs say "Add the Public key as an authorization header using the Bearer scheme". Each request also carries the Secret Key in the JSON body as secretKey (per the collection examples).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/spring-in-africa-openapi.yml
  - https://documenter.getpostman.com/view/10058163/SWLk4RPL
  type: http
slug: spring-in-africa-authentication
source_filename: spring-in-africa-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://documenter.getpostman.com/view/10058163/SWLk4RPL\ndocs: https://documenter.getpostman.com/view/10058163/SWLk4RPL\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: The docs say \"Add the Public key as an authorization header using the Bearer scheme\". Each request also carries the Secret Key in the JSON body as secretKey (per the collection examples).\n  sources:\n  - openapi/spring-in-africa-openapi.yml\n  - https://documenter.getpostman.com/view/10058163/SWLk4RPL\ncredential_issuance: You must be a verified user on wallets.africa or business.wallets.africa. Request or copy API keys under Settings menu -> Developers tab. Those keys are for live transactions only. The docs publish a shared Public/Secret key pair for the sandbox.\nkey_types:\n- public key (Bearer header)\n- secret key (request body field secretKey)\n"
source_yaml_url: https://artifacts.apis.io/spring-in-africa/authentication/spring-in-africa-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Fintech
- Digital Wallets
- Payments
- Africa
- Cryptocurrency
- Digital Assets
---
