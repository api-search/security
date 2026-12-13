---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fitko-routing-api-openapi.yml
  format: yaml
  label: FIT-Connect Routing API
  slug: fit-connect-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-routing-api-openapi.yml
- filename: fitko-antwort-empfangen-api-openapi.yml
  format: yaml
  label: FITKO Antwort empfangen API
  slug: fitko-antwort-empfangen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-empfangen-api-openapi.yml
- filename: fitko-antwort-senden-api-openapi.yml
  format: yaml
  label: FITKO Antwort senden API
  slug: fitko-antwort-senden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-senden-api-openapi.yml
- filename: fitko-area-api-openapi.yml
  format: yaml
  label: FITKO Area API
  slug: fitko-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-area-api-openapi.yml
- filename: fitko-einreichungs-bermittlung-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsübermittlung API
  slug: fitko-einreichungs-bermittlung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungs-bermittlung-api-openapi.yml
- filename: fitko-einreichungsempfang-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsempfang API
  slug: fitko-einreichungsempfang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungsempfang-api-openapi.yml
- filename: fitko-fachlich-api-openapi.yml
  format: yaml
  label: FITKO Fachlich API
  slug: fitko-fachlich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-fachlich-api-openapi.yml
- filename: fitko-search-api-openapi.yml
  format: yaml
  label: FITKO Search API
  slug: fitko-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-search-api-openapi.yml
- filename: fitko-technisch-api-openapi.yml
  format: yaml
  label: FITKO Technisch API
  slug: fitko-technisch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-technisch-api-openapi.yml
- filename: fitko-vorgangsverwaltung-api-openapi.yml
  format: yaml
  label: FITKO Vorgangsverwaltung API
  slug: fitko-vorgangsverwaltung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-vorgangsverwaltung-api-openapi.yml
- filename: fitko-webhooks-api-openapi.yml
  format: yaml
  label: FITKO Webhooks API
  slug: fitko-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-webhooks-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FITKO Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: FITKO secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: FITKO
provider_slug: fitko
scheme_count: 1
schemes:
- description: Authentifizierungsmethode, um den Zugriff nach RFC8725 zu autorisieren
  flows:
  - flow: clientCredentials
    scopes: 3
    tokenUrl: https://auth-testing.fit-connect.fitko.dev/token
  name: OAuth2
  sources:
  - openapi/fitko-submission-api-openapi.yml
  type: oauth2
slug: fitko-authentication
source_filename: fitko-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/fitko-submission-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth-testing.fit-connect.fitko.dev/token\n    scopes: 3\n  description: Authentifizierungsmethode, um den Zugriff nach RFC8725 zu autorisieren\n  sources:\n  - openapi/fitko-submission-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fitko/authentication/fitko-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Government
- Public Sector
- E-Government
- Germany
- Digital Administration
- Interoperability
---
