---
anonymous_access: false
api_key_in: []
api_specs:
- filename: retasc-com-openapi-generated.yml
  format: yaml
  label: Retasc API
  slug: retasc-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retasc-com/openapi/_ae-authored/retasc-com-openapi-generated.yml
auth_types: []
description: Agents authenticate to Retasc with one bearer key that names a project and the human behind it.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Retasc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Retasc declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Retasc
provider_slug: retasc-com
scheme_count: 1
schemes:
- evidence: Agents authenticate to Retasc with one bearer key that names a project and the human behind it.
  header: Authorization
  how_to_obtain: Human runs `npx @retasc/cli@latest bind`, `npx @retasc/cli@latest join <invite>`, `retasc key mint --org-id <id> --project-id <id>` or uses the dashboard to mint a key.
  location: header
  name: Bearer
  type: http-bearer
slug: retasc-com-authentication
source_filename: retasc-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.retasc.com/auth.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.retasc.com/auth.md\nsources:\n- https://docs.retasc.com/auth.md\n- https://docs.retasc.com/auth\n- https://docs.retasc.com/quickstart.md\n- https://docs.retasc.com/onboarding-owner.md\ndescription: Agents authenticate to Retasc with one bearer key that names a project and the human behind it.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Agents authenticate to Retasc with one bearer key that names a project and the human behind it.\n  location: header\n  header: Authorization\n  how_to_obtain: Human runs `npx @retasc/cli@latest bind`, `npx @retasc/cli@latest join <invite>`, `retasc key mint --org-id <id> --project-id\n    <id>` or uses the dashboard to mint a key.\ndocs: https://docs.retasc.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/retasc-com/authentication/retasc-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Work Queue
- Issue Tracking
- Automation
- Collaboration
---
