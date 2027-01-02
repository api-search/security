---
anonymous_access: false
api_key_in: []
api_specs:
- filename: interlink-create-api-openapi.yml
  format: yaml
  label: Interlink Create API
  slug: interlink-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-create-api-openapi.yml
- filename: interlink-createpodgroup-api-openapi.yml
  format: yaml
  label: Interlink Create Pod Group API
  slug: interlink-createpodgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-createpodgroup-api-openapi.yml
- filename: interlink-delete-api-openapi.yml
  format: yaml
  label: Interlink Delete API
  slug: interlink-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-delete-api-openapi.yml
- filename: interlink-getlogs-api-openapi.yml
  format: yaml
  label: Interlink Get Logs API
  slug: interlink-getlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-getlogs-api-openapi.yml
- filename: interlink-pinglink-api-openapi.yml
  format: yaml
  label: Interlink Pinglink API
  slug: interlink-pinglink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-pinglink-api-openapi.yml
- filename: interlink-status-api-openapi.yml
  format: yaml
  label: Interlink Status API
  slug: interlink-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-status-api-openapi.yml
auth_types: []
description: 'Authentication Options InterLink supports two authentication methods for secure communication: OIDC Authentication (OAuth2 Proxy) - Described in this guide mTLS Authentication (Mutual TLS) - See the mTLS Deployment Guide for detailed instructions'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Interlink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Interlink declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Interlink
provider_slug: interlink
scheme_count: 1
schemes:
- evidence: 'Authentication Options InterLink supports two authentication methods for secure communication: OIDC Authentication (OAuth2 Proxy) - Described in this guide'
  flows:
  - authorization_code
  how_to_obtain: You first need to initialize an OIDC client with your Identity Provider (IdP).
  name: OIDC
  scopes:
  - openid
  - email
  - offline_access
  - profile
  type: oauth2
slug: interlink-authentication
source_filename: interlink-authentication.yml
source_heading: Authentication Profile
source_url: https://interlink-project.dev/docs/cookbook/edge
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://interlink-project.dev/docs/cookbook/edge\nsources:\n- https://interlink-project.dev/docs/cookbook/edge\ndescription: 'Authentication Options InterLink supports two authentication methods for secure communication: OIDC Authentication (OAuth2 Proxy)\n  - Described in this guide mTLS Authentication (Mutual TLS) - See the mTLS Deployment Guide for detailed instructions'\nschemes:\n- type: oauth2\n  name: OIDC\n  evidence: 'Authentication Options InterLink supports two authentication methods for secure communication: OIDC Authentication (OAuth2 Proxy)\n    - Described in this guide'\n  flows:\n  - authorization_code\n  scopes:\n  - openid\n  - email\n  - offline_access\n  - profile\n  how_to_obtain: You first need to initialize an OIDC client with your Identity Provider (IdP).\ndocs: https://interlink-project.dev/docs/cookbook/edge\nnote: 1 extracted row(s) were dropped because\
  \ their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/interlink/authentication/interlink-authentication.yml
summary_line: 1 scheme
tags:
- HPC
- Kubernetes
- Multi-Cluster
- Networking
- Virtual Kubelet
---
