---
anonymous_access: true
api_key_in: []
api_specs:
- filename: sanvivo-openapi-generated.yml
  format: yaml
  label: Sanvivo Cannabis Partner API
  slug: sanvivo-cannabis-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanvivo/openapi/_ae-authored/sanvivo-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sanvivo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sanvivo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sanvivo
provider_slug: sanvivo
scheme_count: 2
schemes:
- applies_to:
  - get_api_products
  name: none
  note: Documented as public ("GET · öffentlich").
  type: none
- applies_to:
  - post_api_orders_partner
  in: header
  name: ApiKeyAuth
  note: The docs page prints a key value in its example header; it is not reproduced here. Partner access is requested by email; partner_id 100 is the documented test value.
  parameter: x-api-key
  type: apiKey
slug: sanvivo-authentication
source_filename: sanvivo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://sanvivo-cannabis-apotheke.de/partner\ndocs: https://sanvivo-cannabis-apotheke.de/partner\nsummary: The product-data endpoint (GET /api/products) is documented as public with no credentials (\"GET · öffentlich\"). The prescription-submission endpoint (POST /api/orders/partner on platform.sanvivo-cannabis.de) is documented as \"POST · API-Key\" and requires an x-api-key request header plus a partner_id; access is requested from the pharmacy (\"API-Zugang anfragen\", hello@sanvivo-apotheke.de). Prescriptions must additionally carry a qualified electronic signature (QES).\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - get_api_products\n  note: Documented as public (\"GET · öffentlich\").\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  applies_to:\n  - post_api_orders_partner\n  note: The docs page prints a key value in its example header; it is not reproduced here. Partner access\
  \ is requested by email; partner_id 100 is the documented test value.\n"
source_yaml_url: https://artifacts.apis.io/sanvivo/authentication/sanvivo-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Pharmacy
- Healthcare
- E-Prescription
- Medical Cannabis
- Germany
- Telehealth
- Pharmacy Platform
---
