---
anonymous_access: false
api_key_in: []
api_specs:
- filename: google-cloud-certificate-manager-certificatemaps-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Certificate Maps API
  slug: google-cloud-certificate-manager-certificatemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-certificatemaps-api-openapi.yml
- filename: google-cloud-certificate-manager-certificates-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Certificates API
  slug: google-cloud-certificate-manager-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-certificates-api-openapi.yml
- filename: google-cloud-certificate-manager-dnsauthorizations-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Dns Authorizations API
  slug: google-cloud-certificate-manager-dnsauthorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-dnsauthorizations-api-openapi.yml
- filename: google-cloud-certificate-manager-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Projects API
  slug: google-cloud-certificate-manager-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-projects-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Google Cloud Certificate Manager Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Google Cloud Certificate Manager secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Google Cloud Certificate Manager
provider_slug: google-cloud-certificate-manager
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  sources:
  - openapi/certificate-manager-api-openapi.yml
  type: oauth2
slug: google-cloud-certificate-manager-authentication
source_filename: google-cloud-certificate-manager-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/certificate-manager-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n    scopes: 1\n  sources:\n  - openapi/certificate-manager-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-certificate-manager/authentication/google-cloud-certificate-manager-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Certificate Management
- Certificates
- Load Balancing
- Security
- SSL
- TLS
---
