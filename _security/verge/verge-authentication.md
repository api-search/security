---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verge-openapi-generated.yml
  format: yaml
  label: VergeIO API
  slug: verge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verge/openapi/_ae-authored/verge-openapi-generated.yml
auth_types: []
description: API keys are used as Bearer tokens in the HTTP Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VergeIO Authentication
name_suffix: Authentication
oauth_flows: []
overview: VergeIO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VergeIO
provider_slug: verge
scheme_count: 1
schemes:
- evidence: 'API keys are used in the HTTP Authorization header as Bearer tokens:'
  header: Authorization
  location: header
  name: API Key
  type: http-bearer
slug: verge-authentication
source_filename: verge-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.verge.io/automate-protect-and-extend/shared-admin-surfaces/api-keys.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.verge.io/automate-protect-and-extend/shared-admin-surfaces/api-keys.md\nsources:\n- https://docs.verge.io/automate-protect-and-extend/shared-admin-surfaces/api-keys.md\n- https://docs.verge.io/vsm/run-the-platform/authentication.md\n- https://docs.verge.io/vsm/run-the-platform/authentication/single-sign-on.md\n- https://docs.verge.io/vsm/run-the-platform/authentication/access.md\ndescription: API keys are used as Bearer tokens in the HTTP Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'API keys are used in the HTTP Authorization header as Bearer tokens:'\n  location: header\n  header: Authorization\ndocs: https://docs.verge.io/automate-protect-and-extend/shared-admin-surfaces/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/verge/authentication/verge-authentication.yml
summary_line: 1 scheme
tags:
- Private Cloud
- Hyperconverged
- Infrastructure
- Virtualization
- Storage
- Networking
---
