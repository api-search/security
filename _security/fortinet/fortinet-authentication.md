---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fortinet-openapi-generated.yml
  format: yaml
  label: FortiSIEM REST API
  slug: fortisiem-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortinet/openapi/_ae-authored/fortinet-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fortinet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fortinet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fortinet
provider_slug: fortinet
scheme_count: 1
schemes:
- api: FortiSIEM REST API
  description: User name and password of a FortiSIEM account with the appropriate access, given as <organization>/<user>; Enterprise deployments use "super" as the organization (the docs show "curl -k -u super/admin:<password>"). Service Provider deployments use the Super Global account or an organization-specific account.
  name: basicAuth
  scheme: basic
  type: http
slug: fortinet-authentication
source_filename: fortinet-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Fortinet authentication\ngenerated: '2026-12-02'\nmethod: searched\nsource: https://docs.fortinet.com/document/fortisiem/6.7.0/integration-api-guide/581837/get-cmdb-device-list\ndocs: https://docs.fortinet.com/document/fortisiem/6.7.0/integration-api-guide/581837/get-cmdb-device-list\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  api: FortiSIEM REST API\n  description: >-\n    User name and password of a FortiSIEM account with the appropriate access, given as\n    <organization>/<user>; Enterprise deployments use \"super\" as the organization (the docs show\n    \"curl -k -u super/admin:<password>\"). Service Provider deployments use the Super Global account\n    or an organization-specific account.\n"
source_yaml_url: https://artifacts.apis.io/fortinet/authentication/fortinet-authentication.yml
summary_line: 1 scheme
tags:
- Cybersecurity
- Networking
- Firewall
- Cloud Security
- Artificial Intelligence
---
