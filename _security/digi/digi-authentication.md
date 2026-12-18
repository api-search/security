---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 23247703-e58ccc9b-ed40-40f7-8b11-7c40bbf19c33
  format: yaml
  label: Digi Onboarding API (Legajos)
  slug: digi-onboarding-api
  spec_type: Postman
  url: https://www.postman.com/cloudy-firefly-438699/workspace/onboarding-public/collection/23247703-e58ccc9b-ed40-40f7-8b11-7c40bbf19c33
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Digi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Digi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Digi
provider_slug: digi
scheme_count: 1
schemes:
- credential_note: The application secret is sent as a URL path segment of a GET request. The docs call it "Propiedad no pública".
  description: The client receives an application ID and secret from Digiventures. GET /authorization/:applicationId/:secret returns {authorization, expiration, api.version}. "El token deberá pasarse con la propiedad “authorization” como parámetro del querystring, header o cookie. Se buscará la existencia en al menos una de estas tres opciones en el orden definido. Posee una persistencia de 24 horas."
  expiry_behaviour: En caso de expiración se retornará un estado 403 (forbidden) en todos los endpoint protegidos a consumir.
  in:
  - query
  - header
  - cookie
  name: ApplicationToken
  parameter: authorization
  token_endpoint:
    production: https://api.production.digiventures.la/authorization/:applicationId/:secret
    qa: https://api.qa.digiventures.la/authorization/:applicationId/:secret
  token_lifetime: 24 hours
  type: apiKey
slug: digi-authentication
source_filename: digi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://portal.digitech.la/knowledge/apis-autenticacion\ndocs: https://portal.digitech.la/knowledge/apis-autenticacion\nname: Digi authentication\nschemes:\n- name: ApplicationToken\n  type: apiKey\n  in: [query, header, cookie]\n  parameter: authorization\n  description: The client receives an application ID and secret from Digiventures. GET /authorization/:applicationId/:secret returns {authorization, expiration, api.version}. \"El token deberá pasarse con la propiedad “authorization” como parámetro del querystring, header o cookie. Se buscará la existencia en al menos una de estas tres opciones en el orden definido. Posee una persistencia de 24 horas.\"\n  token_endpoint:\n    production: https://api.production.digiventures.la/authorization/:applicationId/:secret\n    qa: https://api.qa.digiventures.la/authorization/:applicationId/:secret\n  token_lifetime: 24 hours\n  expiry_behaviour: \"En caso de expiración se retornará\
  \ un estado 403 (forbidden) en todos los endpoint protegidos a consumir.\"\n  credential_note: The application secret is sent as a URL path segment of a GET request. The docs call it \"Propiedad no pública\".\noauth2: false\napplications: Each client can hold several applications with different configurations, in test and production. GET /:version/application/:id returns the application configuration, including which legajo/user/tenant properties are unavailable or hidden.\nspec_evidence: The provider's sdk repo api.yaml (https://github.com/DigiventuresFintech/sdk/blob/HEAD/api.yaml) declares securitySchemes.ApiKeyAuth {type apiKey, in query, name authorization}.\n"
source_yaml_url: https://artifacts.apis.io/digi/authentication/digi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Digital Onboarding
- KYC
- Identity Verification
- Open Banking
- Credit Scoring
- Fraud Prevention
- Latin America
---
