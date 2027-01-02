---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AASHTOWare Authentication
name_suffix: Authentication
oauth_flows: []
overview: AASHTOWare secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AASHTOWare
provider_slug: aashtoware-org
scheme_count: 2
schemes:
- description: 'Subscription keys generated per subscription in the Developer Portal (Profile/Subscriptions). Example from the docs - curl -X GET "https://api.aashtoware.org/awdemo/ping" -H "Ocp-Apim-Subscription-Key: YOUR_API_KEY_HERE".'
  header: Ocp-Apim-Subscription-Key
  in: header
  name: Ocp-Apim-Subscription-Key
  source: https://developer.aashtoware.org/public/aoapi-portal-access
  type: apiKey
- description: '"Authentication and authorization use standard protocols such as OAuth2 and token-based access. Access keys (subscription keys) are issued per role via the Developer Portal." No token endpoint or flows are published outside the signed-in portal.'
  name: OAuth2 / token-based access
  source: https://developer.aashtoware.org/public/aoapi-about
  type: oauth2
slug: aashtoware-org-authentication
source_filename: aashtoware-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AASHTOWare OpenAPI authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://developer.aashtoware.org/public/aoapi-portal-access\ndocs: https://developer.aashtoware.org/public/aoapi-portal-access\nnote: No OpenAPI is publicly readable (the developer portal's API list is empty without sign-in), so this profile is read from the portal's public Getting Started and About pages. Getting a key requires an AASHTOWare Store account, an ordered license and approval of the subscription (\"This typically takes 1-2 business days\").\nschemes:\n- name: Ocp-Apim-Subscription-Key\n  type: apiKey\n  in: header\n  header: Ocp-Apim-Subscription-Key\n  description: >-\n    Subscription keys generated per subscription in the Developer Portal (Profile/Subscriptions). Example from the docs - curl -X GET \"https://api.aashtoware.org/awdemo/ping\" -H \"Ocp-Apim-Subscription-Key: YOUR_API_KEY_HERE\".\n  source: https://developer.aashtoware.org/public/aoapi-portal-access\n- name:\
  \ OAuth2 / token-based access\n  type: oauth2\n  description: '\"Authentication and authorization use standard protocols such as OAuth2 and token-based access. Access keys (subscription keys) are issued per role via the Developer Portal.\" No token endpoint or flows are published outside the signed-in portal.'\n  source: https://developer.aashtoware.org/public/aoapi-about\n"
source_yaml_url: https://artifacts.apis.io/aashtoware-org/authentication/aashtoware-org-authentication.yml
summary_line: apiKey/oauth2 · header Ocp-Apim-Subscription-Key · 2 schemes
tags:
- Company
- Transportation
- Government
- Infrastructure
- Bridges
- Pavement
- Construction
- Integration Platform
- API Management
---
