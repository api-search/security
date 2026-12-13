---
anonymous_access: false
api_key_in: []
api_specs:
- filename: datalogz-openapi-generated.yml
  format: yaml
  label: Datalogz API
  slug: datalogz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalogz/openapi/_ae-authored/datalogz-openapi-generated.yml
auth_types: []
description: Authentication methods for Datalogz as described in the Connected apps (OAuth clients) documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Datalogz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Datalogz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Datalogz
provider_slug: datalogz
scheme_count: 1
schemes:
- evidence: Interactive PKCE clients do not have a client secret. Copy the generated client ID into the external application when requested.
  how_to_obtain: Create an Interactive PKCE client, then copy the generated client ID into the external application.
  name: Interactive PKCE
  type: oauth2
slug: datalogz-authentication
source_filename: datalogz-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.datalogz.io/guides/organizational-setup/connected-apps-oauth-clients.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.datalogz.io/guides/organizational-setup/connected-apps-oauth-clients.md\nsources:\n- https://docs.datalogz.io/guides/organizational-setup/connected-apps-oauth-clients.md\n- https://docs.datalogz.io/guides/organizational-setup.md\n- https://docs.datalogz.io/guides/organizational-setup/getting-started.md\n- https://docs.datalogz.io/guides/organizational-setup/connector-onboarding-guide.md\ndescription: Authentication methods for Datalogz as described in the Connected apps (OAuth clients) documentation.\nschemes:\n- type: oauth2\n  name: Interactive PKCE\n  evidence: Interactive PKCE clients do not have a client secret. Copy the generated client ID into the external application when requested.\n  how_to_obtain: Create an Interactive PKCE client, then copy the generated client ID into the external application.\ndocs: https://docs.datalogz.io/guides/organizational-setup/connected-apps-oauth-clients.md\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/datalogz/authentication/datalogz-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data
- Analytics
- Artificial Intelligence
- Business Intelligence
---
