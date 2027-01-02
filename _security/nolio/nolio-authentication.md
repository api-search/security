---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Nolio API as described on the documentation page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nolio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nolio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nolio
provider_slug: nolio
scheme_count: 2
schemes:
- evidence: 'Le token d''accès personnel est le moyen le plus simple d''utiliser l''API : il agit avec ton compte, sans callback ni flux d''autorisation, et reste valable jusqu''à ce que tu le révoques.'
  how_to_obtain: Générer un token dans la section « Application personnelle » puis le copier.
  name: Personal Access Token
  type: other
- evidence: Elle passe par le flux OAuth2 *authorization_code*.
  flows:
  - authorization_code
  how_to_obtain: Demander une application partenaire, puis suivre le flux d'autorisation OAuth2 une fois l'application activée.
  name: Partner Application OAuth2
  type: oauth2
slug: nolio-authentication
source_filename: nolio-authentication.yml
source_heading: Authentication Profile
source_url: https://help.nolio.io/fr/articles/17225815-utiliser-l-api-nolio-token-personnel-permissions-et-quotas.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.nolio.io/fr/articles/17225815-utiliser-l-api-nolio-token-personnel-permissions-et-quotas.md\nsources:\n- https://help.nolio.io/fr/articles/17225815-utiliser-l-api-nolio-token-personnel-permissions-et-quotas.md\ndescription: Authentication methods for Nolio API as described on the documentation page.\nschemes:\n- type: other\n  name: Personal Access Token\n  evidence: 'Le token d''accès personnel est le moyen le plus simple d''utiliser l''API : il agit avec ton compte, sans callback ni flux d''autorisation,\n    et reste valable jusqu''à ce que tu le révoques.'\n  how_to_obtain: Générer un token dans la section « Application personnelle » puis le copier.\n- type: oauth2\n  name: Partner Application OAuth2\n  evidence: Elle passe par le flux OAuth2 *authorization_code*.\n  flows:\n  - authorization_code\n  how_to_obtain: Demander une application partenaire, puis suivre\
  \ le flux d'autorisation OAuth2 une fois l'application activée.\ndocs: https://help.nolio.io/fr/articles/17225815-utiliser-l-api-nolio-token-personnel-permissions-et-quotas.md\n"
source_yaml_url: https://artifacts.apis.io/nolio/authentication/nolio-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sports
- Software-as-a-Service
- Training
- Coaching
---
