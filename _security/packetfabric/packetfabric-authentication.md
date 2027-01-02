---
anonymous_access: false
api_key_in: []
api_specs:
- filename: packetfabric-core-openapi-generated.yml
  format: yaml
  label: PacketFabric core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetfabric/openapi/_ae-authored/packetfabric-core-openapi-generated.yml
- filename: packetfabric-examples-openapi-generated.yml
  format: yaml
  label: PacketFabric examples API
  slug: examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetfabric/openapi/_ae-authored/packetfabric-examples-openapi-generated.yml
- filename: packetfabric-v2-openapi-generated.yml
  format: yaml
  label: PacketFabric v2 API
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetfabric/openapi/_ae-authored/packetfabric-v2-openapi-generated.yml
auth_types: []
description: Authentication methods as described on PacketFabric pages
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PacketFabric Authentication
name_suffix: Authentication
oauth_flows: []
overview: PacketFabric declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PacketFabric
provider_slug: packetfabric
scheme_count: 2
schemes:
- evidence: 'Email / Username

    Password

    Login'
  name: Portal login (email/username and password)
  type: other
- evidence: Sign in with SSO
  name: Single Sign-On (SSO)
  type: other
slug: packetfabric-authentication
source_filename: packetfabric-authentication.yml
source_heading: Authentication Profile
source_url: https://portal.packetfabric.com/auth/login
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://portal.packetfabric.com/auth/login\nsources:\n- https://portal.packetfabric.com/auth/login\n- https://portal.packetfabric.com/auth/login\n- https://docs.packetfabric.com/cloud/aws/hosted/credentials/\n- https://docs.packetfabric.com/admin/company/credentials/\ndescription: Authentication methods as described on PacketFabric pages\nschemes:\n- type: other\n  name: Portal login (email/username and password)\n  evidence: 'Email / Username\n\n    Password\n\n    Login'\n- type: other\n  name: Single Sign-On (SSO)\n  evidence: Sign in with SSO\ndocs: https://portal.packetfabric.com/auth/login\n"
source_yaml_url: https://artifacts.apis.io/packetfabric/authentication/packetfabric-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Networking
- Cloud
- Infrastructure
---
