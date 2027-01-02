---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nao-labs-openapi-generated.yml
  format: yaml
  label: nao Labs API
  slug: nao-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nao-labs/openapi/_ae-authored/nao-labs-openapi-generated.yml
auth_types: []
description: Authentication methods for nao Labs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: nao Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: nao Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: nao Labs
provider_slug: nao-labs
scheme_count: 1
schemes:
- evidence: Microsoft SSO is implemented via OAuth against Azure AD (Entra ID). When configured, the nao login page exposes a **Sign in with Microsoft** button...
  how_to_obtain: Set AZURE_AD_CLIENT_ID, AZURE_AD_CLIENT_SECRET, and AZURE_AD_TENANT_ID environment variables on the nao deployment.
  name: Microsoft SSO (Azure AD / Entra ID)
  type: oauth2
slug: nao-labs-authentication
source_filename: nao-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getnao.io/nao-agent/chat/admin/two-factor-authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getnao.io/nao-agent/chat/admin/two-factor-authentication.md\nsources:\n- https://docs.getnao.io/nao-agent/chat/admin/two-factor-authentication.md\n- https://docs.getnao.io/nao-agent/enterprise/authentication.md\n- https://docs.getnao.io/nao-agent/quickstart.md\n- https://docs.getnao.io/nao-agent/context-builder/git-repository.md\ndescription: Authentication methods for nao Labs\nschemes:\n- type: oauth2\n  name: Microsoft SSO (Azure AD / Entra ID)\n  evidence: Microsoft SSO is implemented via OAuth against Azure AD (Entra ID). When configured, the nao login page exposes a **Sign in with Microsoft**\n    button...\n  how_to_obtain: Set AZURE_AD_CLIENT_ID, AZURE_AD_CLIENT_SECRET, and AZURE_AD_TENANT_ID environment variables on the nao deployment.\ndocs: https://docs.getnao.io/nao-agent/chat/admin/two-factor-authentication.md\nnote: 1 extracted row(s) were dropped because\
  \ their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/nao-labs/authentication/nao-labs-authentication.yml
summary_line: 1 scheme
tags:
- Analytics
- Open Source
- Agentic BI
- Data Platform
- Cloud
---
