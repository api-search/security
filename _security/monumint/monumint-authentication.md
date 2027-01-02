---
anonymous_access: false
api_key_in: []
api_specs:
- filename: monumint-openapi-generated.yml
  format: yaml
  label: Monumint API
  slug: monumint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monumint/openapi/_ae-authored/monumint-openapi-generated.yml
auth_types: []
description: Monumint connects to Salesforce as a dedicated integration user through an External Client App, using the OAuth 2.0 Client Credentials flow.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Monumint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monumint declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Monumint
provider_slug: monumint
scheme_count: 1
schemes:
- evidence: Monumint connects to Salesforce as a dedicated integration user through an External Client App, using the OAuth 2.0 Client Credentials flow.
  flows:
  - client_credentials
  how_to_obtain: Create an External Client App in Salesforce, enable the Client Credentials flow, and copy the Consumer Key and Secret from the app's OAuth Settings.
  name: OAuth 2.0 (Client Credentials)
  scopes:
  - Manage user data via APIs (api)
  type: oauth2
slug: monumint-authentication
source_filename: monumint-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.monumint.com/integrations/salesforce/authentication.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.monumint.com/integrations/salesforce/authentication.md\nsources:\n- https://docs.monumint.com/integrations/salesforce/authentication.md\ndescription: Monumint connects to Salesforce as a dedicated integration user through an External Client App, using the OAuth 2.0 Client Credentials\n  flow.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 (Client Credentials)\n  evidence: Monumint connects to Salesforce as a dedicated integration user through an External Client App, using the OAuth 2.0 Client Credentials\n    flow.\n  flows:\n  - client_credentials\n  scopes:\n  - Manage user data via APIs (api)\n  how_to_obtain: Create an External Client App in Salesforce, enable the Client Credentials flow, and copy the Consumer Key and Secret from the\n    app's OAuth Settings.\ndocs: https://docs.monumint.com/integrations/salesforce/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/monumint/authentication/monumint-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Voice AI
- Conversational Banking
- Natural Language Processing
- Customer Experience
---
