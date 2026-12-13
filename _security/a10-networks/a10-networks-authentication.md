---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: a10-networks-authentication-api-openapi.yml
  format: yaml
  label: A10 Networks Authentication API
  slug: a10-networks-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-authentication-api-openapi.yml
- filename: a10-networks-slb-health-monitor-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Health Monitor API
  slug: a10-networks-slb-health-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-health-monitor-api-openapi.yml
- filename: a10-networks-slb-server-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Server API
  slug: a10-networks-slb-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-server-api-openapi.yml
- filename: a10-networks-slb-service-group-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Service Group API
  slug: a10-networks-slb-service-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-service-group-api-openapi.yml
- filename: a10-networks-slb-virtual-server-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Virtual Server API
  slug: a10-networks-slb-virtual-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-virtual-server-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: A10 Networks Authentication
name_suffix: Authentication
oauth_flows: []
overview: A10 Networks secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: A10 Networks
provider_slug: a10-networks
scheme_count: 1
schemes:
- description: 'Signature returned from POST /axapi/v3/auth, sent as `Authorization: A10 <signature>`.'
  in: header
  name: A10Signature
  parameter: Authorization
  sources:
  - openapi/a10-networks-authentication-api-openapi.yml
  - openapi/a10-networks-slb-health-monitor-api-openapi.yml
  - openapi/a10-networks-slb-server-api-openapi.yml
  - openapi/a10-networks-slb-service-group-api-openapi.yml
  - openapi/a10-networks-slb-virtual-server-api-openapi.yml
  type: apiKey
slug: a10-networks-authentication
source_filename: a10-networks-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/a10-networks-authentication-api-openapi.yml, openapi/a10-networks-slb-health-monitor-api-openapi.yml,\n  openapi/a10-networks-slb-server-api-openapi.yml, openapi/a10-networks-slb-service-group-api-openapi.yml,\n  openapi/a10-networks-slb-virtual-server-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: A10Signature\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Signature returned from POST /axapi/v3/auth, sent as `Authorization: A10 <signature>`.'\n  sources:\n  - openapi/a10-networks-authentication-api-openapi.yml\n  - openapi/a10-networks-slb-health-monitor-api-openapi.yml\n  - openapi/a10-networks-slb-server-api-openapi.yml\n  - openapi/a10-networks-slb-service-group-api-openapi.yml\n  - openapi/a10-networks-slb-virtual-server-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/a10-networks/authentication/a10-networks-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Application Delivery
- Load Balancing
- DDoS Protection
- Application Delivery Controller
- Network Security
- Web Application Firewall
- SSL Decryption
- CGNAT
- Cybersecurity
- Infrastructure
- Kubernetes
- Terraform
- Ansible
- REST API
- Networking
---
