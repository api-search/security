---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fathom Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fathom declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fathom
provider_slug: fathom-one
scheme_count: 1
schemes:
- credential_issuance: Client ID and Client Secret are obtained by contacting Fathom ("you'll need to contact Fathom to obtain")
  flow: clientCredentials
  introduced: v4.1.0 (December 2025) "Adding support for new client credentials authentication flow" (https://docs.fathom.one/api/)
  name: oauth2ClientCredentials
  scopes:
  - https://{your-instance}.fathom.one/api/integrations
  tokenUrl: https://{your-instance}.fathom.one/oauth2/token
  token_reuse: Fathom requires that you reuse access tokens until they expire. Do NOT request a new token for every API call.
  token_url_note: The guide's Python example posts to auth.{your-instance}.fathom.one/oauth2/token while its curl example posts to ${HOSTNAME}.fathom.one/oauth2/token; the guide says to confirm the exact hostname with Fathom.
  token_url_variants:
  - https://auth.{your-instance}.fathom.one/oauth2/token
  - https://{your-instance}.fathom.one/oauth2/token
  type: oauth2
  usage: 'Authorization: Bearer <access_token> on POST requests to https://{your-instance}.fathom.one/api/integrations'
slug: fathom-one-authentication
source_filename: fathom-one-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Fathom authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://docs.fathom.one/api-guide/\ndocs: https://docs.fathom.one/api-guide/\nschemes:\n- name: oauth2ClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://{your-instance}.fathom.one/oauth2/token\n  token_url_variants:\n  - https://auth.{your-instance}.fathom.one/oauth2/token\n  - https://{your-instance}.fathom.one/oauth2/token\n  token_url_note: The guide's Python example posts to auth.{your-instance}.fathom.one/oauth2/token while its curl example posts to ${HOSTNAME}.fathom.one/oauth2/token; the guide says to confirm the exact hostname with Fathom.\n  scopes:\n  - https://{your-instance}.fathom.one/api/integrations\n  credential_issuance: 'Client ID and Client Secret are obtained by contacting Fathom (\"you''ll need to contact Fathom to obtain\")'\n  usage: 'Authorization: Bearer <access_token> on POST requests to https://{your-instance}.fathom.one/api/integrations'\n\
  \  token_reuse: Fathom requires that you reuse access tokens until they expire. Do NOT request a new token for every API call.\n  introduced: v4.1.0 (December 2025) \"Adding support for new client credentials authentication flow\" (https://docs.fathom.one/api/)\nnotes:\n- Per-customer instance hostnames; additional network criteria may be required to enable access across the firewall.\n- A user-agent header \"may be required depending on the security configuration for your deployment\".\n"
source_yaml_url: https://artifacts.apis.io/fathom-one/authentication/fathom-one-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Life Sciences
- Biopharma
- Manufacturing
- Data Automation
- Data Extraction
- GraphQL
- Compliance
---
