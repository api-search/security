---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cegos France Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cegos France declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cegos France
provider_slug: cegos-france
scheme_count: 1
schemes:
- client_authentication: Send client credentials in body
  credential_issuance: Client Id and Client Secret generated from the Application section after Cegos validates a submitted application (up to 48 hours); the secret is shown once and can be reset.
  discovery: https://api.cegos.fr/.well-known/openid-configuration
  evidence: https://api.cegos.fr/Documentations/GetCredential
  flow: clientCredentials
  name: cegosOAuth2
  scopes:
  - api-cegos
  tokenUrl: https://api.cegos.fr/connect/token
  token_lifetime: 1 hour ("Le token est valide pendant 1 heure.")
  type: oauth2
slug: cegos-france-authentication
source_filename: cegos-france-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Cegos France authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://api.cegos.fr/Documentations/MakeFirstCall\ndocs: https://api.cegos.fr/Documentations\nschemes:\n- name: cegosOAuth2\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://api.cegos.fr/connect/token\n  scopes:\n  - api-cegos\n  client_authentication: Send client credentials in body\n  token_lifetime: 1 hour (\"Le token est valide pendant 1 heure.\")\n  credential_issuance: Client Id and Client Secret generated from the Application section after Cegos validates a submitted application (up to 48 hours); the secret is shown once and can be reset.\n  discovery: https://api.cegos.fr/.well-known/openid-configuration\n  evidence: https://api.cegos.fr/Documentations/GetCredential\n"
source_yaml_url: https://artifacts.apis.io/cegos-france/authentication/cegos-france-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Training
- Education
- Learning
- Course Catalog
- OAuth
- France
---
