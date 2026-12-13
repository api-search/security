---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: swipify-fr-brands-api-openapi.yml
  format: yaml
  label: SWIPIFY Brands API
  slug: swipify-fr-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-brands-api-openapi.yml
- filename: swipify-fr-catalog-api-openapi.yml
  format: yaml
  label: SWIPIFY Catalog API
  slug: swipify-fr-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-catalog-api-openapi.yml
- filename: swipify-fr-clients-api-openapi.yml
  format: yaml
  label: SWIPIFY Clients API
  slug: swipify-fr-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-clients-api-openapi.yml
- filename: swipify-fr-compliance-api-openapi.yml
  format: yaml
  label: SWIPIFY Compliance API
  slug: swipify-fr-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-compliance-api-openapi.yml
- filename: swipify-fr-creditnotes-api-openapi.yml
  format: yaml
  label: SWIPIFY Credit Notes API
  slug: swipify-fr-creditnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-creditnotes-api-openapi.yml
- filename: swipify-fr-inbox-api-openapi.yml
  format: yaml
  label: SWIPIFY Inbox API
  slug: swipify-fr-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-inbox-api-openapi.yml
- filename: swipify-fr-invoices-api-openapi.yml
  format: yaml
  label: SWIPIFY Invoices API
  slug: swipify-fr-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-invoices-api-openapi.yml
- filename: swipify-fr-meta-api-openapi.yml
  format: yaml
  label: SWIPIFY Meta API
  slug: swipify-fr-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-meta-api-openapi.yml
- filename: swipify-fr-projects-api-openapi.yml
  format: yaml
  label: SWIPIFY Projects API
  slug: swipify-fr-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-projects-api-openapi.yml
- filename: swipify-fr-quotes-api-openapi.yml
  format: yaml
  label: SWIPIFY Quotes API
  slug: swipify-fr-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-quotes-api-openapi.yml
- filename: swipify-fr-recurringinvoices-api-openapi.yml
  format: yaml
  label: SWIPIFY Recurring Invoices API
  slug: swipify-fr-recurringinvoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-recurringinvoices-api-openapi.yml
- filename: swipify-fr-showcase-api-openapi.yml
  format: yaml
  label: SWIPIFY Showcase API
  slug: swipify-fr-showcase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-showcase-api-openapi.yml
- filename: swipify-fr-stats-api-openapi.yml
  format: yaml
  label: SWIPIFY Stats API
  slug: swipify-fr-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-stats-api-openapi.yml
- filename: swipify-fr-tasks-api-openapi.yml
  format: yaml
  label: SWIPIFY Tasks API
  slug: swipify-fr-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-tasks-api-openapi.yml
- filename: swipify-fr-webhooks-api-openapi.yml
  format: yaml
  label: SWIPIFY Webhooks API
  slug: swipify-fr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipify-fr/openapi/swipify-fr-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SWIPIFY Authentication
name_suffix: Authentication
oauth_flows: []
overview: SWIPIFY secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SWIPIFY
provider_slug: swipify-fr
scheme_count: 2
schemes:
- description: 'Clé API `sk_live_…` (ou `sk_test_…` hors production). S''obtient en

    self-service dans l''application : **Mon compte, rubrique Clés API**

    (compte Pro, propriétaire) ; le secret n''est affiché qu''à la création.


    **Abonnement Pro requis** : l''organisation portant la clé doit avoir un

    abonnement Pro actif, vérifié en continu (résolution mise en cache 5

    minutes au plus ; une résiliation révoque de toute f'
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/swipify-fr-openapi.yml
  type: apiKey
- description: 'La même clé API, présentée dans `Authorization: Bearer <clé>`, comme le font la plupart des clients HTTP.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/swipify-fr-openapi.yml
  type: http
slug: swipify-fr-authentication
source_filename: swipify-fr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/swipify-fr-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: |-\n    Clé API `sk_live_…` (ou `sk_test_…` hors production). S'obtient en\n    self-service dans l'application : **Mon compte, rubrique Clés API**\n    (compte Pro, propriétaire) ; le secret n'est affiché qu'à la création.\n\n    **Abonnement Pro requis** : l'organisation portant la clé doit avoir un\n    abonnement Pro actif, vérifié en continu (résolution mise en cache 5\n    minutes au plus ; une résiliation révoque de toute f\n  sources:\n  - openapi/swipify-fr-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'La même clé API, présentée dans `Authorization: Bearer <clé>`, comme le font\n    la plupart des clients HTTP.'\n  sources:\n  - openapi/swipify-fr-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/swipify-fr/authentication/swipify-fr-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
---
