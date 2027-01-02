---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perms-io-openapi-generated.yml
  format: yaml
  label: Permio Permissions API
  slug: perms-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perms-io/openapi/_ae-authored/perms-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Permio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Permio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Permio
provider_slug: perms-io
scheme_count: 1
schemes:
- access_levels:
  - allows: Check, BatchCheck, ListAccess, ListPrincipalsWithAccess and the read-only calls
    level: check (default)
    role: apikey.checker
  - allows: everything above plus creating, updating and deleting permissions, roles and groups, granting and revoking, and group membership
    level: full access
    role: apikey.manager
  grpc_metadata: 'authorization: Bearer perms_...'
  header: 'Authorization: Bearer perms_...'
  key_format: perms_ + 32 random base62 characters + 6-character checksum (44 characters); the checksum is a CRC32 of the random part
  legacy: Older keys were issued as JWTs. These are still accepted.
  lifecycle: Shown once at creation; only a hash is stored; dashboard keys do not expire; invalidation is immediate and cannot be undone.
  name: API key
  scheme: bearer
  scope: A key belongs to one project; the organisation is worked out from the key.
  type: http
slug: perms-io-authentication
source_filename: perms-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Permio authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.perms.io/concepts/api-keys/\ndocs: https://docs.perms.io/concepts/api-keys/\nschemes:\n- type: http\n  scheme: bearer\n  name: API key\n  header: 'Authorization: Bearer perms_...'\n  grpc_metadata: 'authorization: Bearer perms_...'\n  key_format: perms_ + 32 random base62 characters + 6-character checksum (44 characters); the checksum is a CRC32\n    of the random part\n  legacy: Older keys were issued as JWTs. These are still accepted.\n  scope: A key belongs to one project; the organisation is worked out from the key.\n  access_levels:\n  - level: check (default)\n    role: apikey.checker\n    allows: Check, BatchCheck, ListAccess, ListPrincipalsWithAccess and the read-only calls\n  - level: full access\n    role: apikey.manager\n    allows: everything above plus creating, updating and deleting permissions, roles and groups, granting and revoking,\n      and group membership\n  lifecycle:\
  \ Shown once at creation; only a hash is stored; dashboard keys do not expire; invalidation is immediate\n    and cannot be undone.\noauth:\n  supported: false\n  note: The MCP docs state OAuth sign-in is not supported yet; the dashboard uses Firebase ID tokens.\n"
source_yaml_url: https://artifacts.apis.io/perms-io/authentication/perms-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Authorization
- RBAC
- Access Control
- Permissions
- Identity and Access Management
- gRPC
- MCP
- Security
---
