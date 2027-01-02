---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trustero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trustero declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trustero
provider_slug: trustero
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'apiclient.go: "Dial makes a GRPC connection to Trustero GRPC service.  A Trustero JWT bearer token must be provided." The SDK wraps the token in an oauth2.StaticTokenSource and sends it as gRPC per-RPC credentials on a TLS connection. The receptor CLI takes it as the first positional argument ("scan <trustero_access_token>|dryrun").'
  name: receptorBearerToken
  notes: receptor.md says GetLaunchConfig "requires the receptor's bearer token and the token's receptor identifier must match the configuration's receptor_object_id."
  obtained_from: Issued by Trustero to a configured receptor; the public docs do not describe how to obtain one (the Receptor Developer Guide is available from Trustero Support).
  scheme: bearer
  transport: gRPC per-RPC credentials over TLS
  type: http
- description: Separate from the Trustero token, receptors carry the third-party service provider credential (passed as --credentials, base64 URL encoded) and report whether it is valid via the Verified RPC.
  name: serviceProviderCredential
  type: other
slug: trustero-authentication
source_filename: trustero-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Trustero authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://github.com/trustero/api/blob/main/go/receptor_sdk/client/apiclient.go\n- https://github.com/trustero/api/blob/main/go/receptor_sdk/cmd/scan.go\n- https://github.com/trustero/api/blob/main/docs/receptor_v1/receptor.md\ndocs: https://github.com/trustero/api/blob/main/docs/receptor_v1/receptor.md\nschemes:\n- name: receptorBearerToken\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  transport: gRPC per-RPC credentials over TLS\n  description: 'apiclient.go: \"Dial makes a GRPC connection to Trustero GRPC service.  A Trustero JWT bearer token must be provided.\" The SDK wraps the token in an oauth2.StaticTokenSource and sends it as gRPC per-RPC credentials on a TLS connection. The receptor CLI takes it as the first positional argument (\"scan <trustero_access_token>|dryrun\").'\n  obtained_from: Issued by Trustero to a configured receptor; the public docs do not describe how to obtain\
  \ one (the Receptor Developer Guide is available from Trustero Support).\n  notes: 'receptor.md says GetLaunchConfig \"requires the receptor''s bearer token and the token''s receptor identifier must match the configuration''s receptor_object_id.\"'\n- name: serviceProviderCredential\n  type: other\n  description: Separate from the Trustero token, receptors carry the third-party service provider credential (passed as --credentials, base64 URL encoded) and report whether it is valid via the Verified RPC.\noauth_scopes: none documented\n"
source_yaml_url: https://artifacts.apis.io/trustero/authentication/trustero-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Compliance
- GRC
- Security
- Artificial Intelligence
- Risk Management
- Audit
---
