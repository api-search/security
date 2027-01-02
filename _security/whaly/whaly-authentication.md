---
anonymous_access: false
api_key_in: []
api_specs:
- filename: whaly-cdn-api-openapi.yml
  format: yaml
  label: Whaly CDN API
  slug: whaly-cdn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-cdn-api-openapi.yml
- filename: whaly-documents-api-openapi.yml
  format: yaml
  label: Whaly Documents API
  slug: whaly-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-documents-api-openapi.yml
- filename: whaly-exports-api-openapi.yml
  format: yaml
  label: Whaly Exports API
  slug: whaly-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-exports-api-openapi.yml
- filename: whaly-object-events-api-openapi.yml
  format: yaml
  label: Whaly Object Events API
  slug: whaly-object-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-object-events-api-openapi.yml
- filename: whaly-object-storage-api-openapi.yml
  format: yaml
  label: Whaly Object Storage API
  slug: whaly-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-object-storage-api-openapi.yml
- filename: whaly-objects-api-openapi.yml
  format: yaml
  label: Whaly Objects API
  slug: whaly-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-objects-api-openapi.yml
- filename: whaly-partner-portals-api-openapi.yml
  format: yaml
  label: Whaly Partner Portals API
  slug: whaly-partner-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-partner-portals-api-openapi.yml
- filename: whaly-roles-api-openapi.yml
  format: yaml
  label: Whaly Roles API
  slug: whaly-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-roles-api-openapi.yml
- filename: whaly-user-attributes-api-openapi.yml
  format: yaml
  label: Whaly User Attributes API
  slug: whaly-user-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-user-attributes-api-openapi.yml
- filename: whaly-warehouses-api-openapi.yml
  format: yaml
  label: Whaly Warehouses API
  slug: whaly-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-warehouses-api-openapi.yml
auth_types: []
description: Authentication to the API is performed via HTTP Bearer Auth. Provide your Secret key as the Bearer value in your Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Whaly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Whaly declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Whaly
provider_slug: whaly
scheme_count: 1
schemes:
- evidence: Authentication to the API is performed via **HTTP Bearer Auth**. Provide your Secret key as the Bearer value in your Authorization header.
  header: Authorization
  how_to_obtain: View and manage your Secret keys in your Whaly settings panel (Service Account Secret Keys). Secret keys have the prefix `sk`.
  location: header
  name: Bearer
  type: http-bearer
slug: whaly-authentication
source_filename: whaly-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.whaly.io/rest-api/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.whaly.io/rest-api/authentication\nsources:\n- https://developers.whaly.io/rest-api/authentication.md\n- https://developers.whaly.io/rest-api/authentication\n- https://docs.whaly.io/connectors/warehouse-setup\n- https://help.whaly.io/core-concepts/getting-started\ndescription: Authentication to the API is performed via HTTP Bearer Auth. Provide your Secret key as the Bearer value in your Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Authentication to the API is performed via **HTTP Bearer Auth**. Provide your Secret key as the Bearer value in your Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: View and manage your Secret keys in your Whaly settings panel (Service Account Secret Keys). Secret keys have the prefix `sk`.\nnote: All API requests must be made over HTTPS; calls over plain HTTP\
  \ will fail.\ndocs: https://developers.whaly.io/rest-api/authentication\nkey_prefix: sk\ntransport: 'Authorization: Bearer <secret key> over HTTPS only'\nnotes:\n- The Whaly API uses Service Account Secret Keys to authenticate requests.\n- Secret keys have the prefix sk; access is governed by the roles and sharings of the attached Service Account.\n- Calls made over plain HTTP will fail. API requests without authentication will also fail.\nother_schemes:\n- name: Embed API signed URL\n  type: jwt\n  algorithm: HS256\n  secret: organization Client Secret (Settings > Org admin > General Settings)\n  docs: https://developers.whaly.io/embed-api/embed-api\n  note: Your server signs a short-lived token with the Client Secret; Whaly checks the signature and expiry on every call.\n"
source_yaml_url: https://artifacts.apis.io/whaly/authentication/whaly-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Analytics
- Business Intelligence
- Sales
- Revenue Intelligence
- Retail
- Data Warehouse
- Embedded Analytics
---
