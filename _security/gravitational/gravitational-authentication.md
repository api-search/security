---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gravitational-openapi-generated.yml
  format: yaml
  label: Gravitational API
  slug: gravitational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravitational/openapi/_ae-authored/gravitational-openapi-generated.yml
auth_types: []
description: Teleport authenticates clients using short‑lived X.509 certificates presented over mutually authenticated TLS (mTLS) connections.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gravitational Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gravitational declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gravitational
provider_slug: gravitational
scheme_count: 1
schemes:
- evidence: Clients always initiate mutual TLS or mutual SSH connections.
  name: mTLS
  type: mtls
slug: gravitational-authentication
source_filename: gravitational-authentication.yml
source_heading: Authentication Profile
source_url: https://goteleport.com/docs/reference/architecture/authentication/
source_yaml: "generated: '2026-12-03'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://goteleport.com/docs/reference/architecture/authentication/\nsources:\n- https://goteleport.com/docs/reference/architecture/authentication/\n- https://goteleport.com/docs/ver/20.x/reference/architecture/authentication/\n- https://goteleport.com/docs/ver/19.x/reference/architecture/authentication/\n- https://goteleport.com/docs/reference/architecture/authentication.md\ndescription: Teleport authenticates clients using short‑lived X.509 certificates presented over mutually authenticated TLS (mTLS) connections.\nschemes:\n- type: mtls\n  name: mTLS\n  evidence: Clients always initiate mutual TLS or mutual SSH connections.\ndocs: https://goteleport.com/docs/reference/architecture/authentication/\n"
source_yaml_url: https://artifacts.apis.io/gravitational/authentication/gravitational-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Identity
- Security
- Zero Trust
- Artificial Intelligence
---
