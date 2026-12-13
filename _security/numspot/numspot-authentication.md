---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: numspot-catalogue-api-openapi.yml
  format: yaml
  label: Numspot Catalogue API
  slug: numspot-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-catalogue-api-openapi.yml
- filename: numspot-compute-api-openapi.yml
  format: yaml
  label: Numspot Compute API
  slug: numspot-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-compute-api-openapi.yml
- filename: numspot-connectivity-api-openapi.yml
  format: yaml
  label: Numspot Connectivity API
  slug: numspot-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-connectivity-api-openapi.yml
- filename: numspot-identity-access-management-api-openapi.yml
  format: yaml
  label: Numspot Identity Access Management API
  slug: numspot-identity-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-identity-access-management-api-openapi.yml
- filename: numspot-inventory-api-openapi.yml
  format: yaml
  label: Numspot Inventory API
  slug: numspot-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-inventory-api-openapi.yml
- filename: numspot-kubernetes-api-openapi.yml
  format: yaml
  label: Numspot Kubernetes API
  slug: numspot-kubernetes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-kubernetes-api-openapi.yml
- filename: numspot-object-storage-api-openapi.yml
  format: yaml
  label: Numspot Object Storage API
  slug: numspot-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-object-storage-api-openapi.yml
- filename: numspot-postgresql-api-openapi.yml
  format: yaml
  label: Numspot Postgre SQL API
  slug: numspot-postgresql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-postgresql-api-openapi.yml
- filename: numspot-registry-api-openapi.yml
  format: yaml
  label: Numspot Registry API
  slug: numspot-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-registry-api-openapi.yml
- filename: numspot-secret-api-openapi.yml
  format: yaml
  label: Numspot Secret API
  slug: numspot-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-secret-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: Numspot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Numspot secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Numspot
provider_slug: numspot
scheme_count: 4
schemes:
- description: AWS V4 signature authorization header
  in: header
  name: AwsSigV4
  parameter: Authorization
  sources:
  - openapi/numspot-object-storage-openapi.yml
  type: apiKey
- description: Presigned-URL authentication via the X-Amz-* query parameters (X-Amz-Algorithm, X-Amz-Credential, X-Amz-Date, X-Amz-Expires, X-Amz-SignedHeaders and X-Amz-Signature). The signature parameter is not re-verified server-side; credential ownership is validated instead (see docs/presign-flow-comparison.md).
  in: query
  name: AwsSigV4Presigned
  parameter: X-Amz-Signature
  sources:
  - openapi/numspot-object-storage-openapi.yml
  type: apiKey
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/numspot-openapi.yml
  type: http
- name: BasicAuth
  scheme: basic
  sources:
  - openapi/numspot-openapi.yml
  type: http
slug: numspot-authentication
source_filename: numspot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/numspot-object-storage-openapi.yml, openapi/numspot-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: AwsSigV4\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: AWS V4 signature authorization header\n  sources:\n  - openapi/numspot-object-storage-openapi.yml\n- name: AwsSigV4Presigned\n  type: apiKey\n  in: query\n  parameter: X-Amz-Signature\n  description: Presigned-URL authentication via the X-Amz-* query parameters (X-Amz-Algorithm,\n    X-Amz-Credential, X-Amz-Date, X-Amz-Expires, X-Amz-SignedHeaders and X-Amz-Signature). The\n    signature parameter is not re-verified server-side; credential ownership is validated instead\n    (see docs/presign-flow-comparison.md).\n  sources:\n  - openapi/numspot-object-storage-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/numspot-openapi.yml\n\
  - name: BasicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/numspot-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/numspot/authentication/numspot-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Cloud
- Sovereign Cloud
- Infrastructure-as-a-Service
- Object Storage
- Kubernetes
- France
---
