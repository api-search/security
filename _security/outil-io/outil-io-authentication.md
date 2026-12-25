---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Outil.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Outil.io declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Outil.io
provider_slug: outil-io
scheme_count: 4
schemes:
- evidence: 'créez une clé dans Paramètres → API & MCP et transmettez-la dans l’en-tête Authorization: Bearer outil_…. La clé a un rôle (lecture seule, éditeur, administrateur ou propriétaire)'
  format: 'Authorization: Bearer outil_…'
  name: api-key-bearer
  roles:
  - lecture seule
  - éditeur
  - administrateur
  - propriétaire
  scheme: bearer
  source: https://outil.io/serveur-mcp
  surface:
  - MCP server
  - API calls
  type: http
- evidence: 'Avec OAuth, votre client ouvre Outil : vous choisissez le projet et le niveau d’accès, limité à votre propre rôle. L’accès se renouvelle tout seul tant qu’il sert.'
  name: oauth2-mcp
  note: Flow type, endpoints and scopes are not documented on the page (the MCP registry record mentions scope mcp).
  source: https://outil.io/serveur-mcp
  surface:
  - MCP server
  type: oauth2
- evidence: 'Le secret, montré une seule fois, se place dans l’en-tête Authorization: Bearer ou dans l’adresse directe.'
  in: header or URL
  name: webhook-secret
  source: https://outil.io/api-webhooks
  surface:
  - workflow webhook
  - external form
  type: apiKey
- direction: outbound
  evidence: Webhook Pay signé Signature HMAC, identifiant d’événement et relance.
  header: Outil-Signature
  name: pay-webhook-signature
  source: https://outil.io/api-webhooks
  type: hmac-signature
slug: outil-io-authentication
source_filename: outil-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://outil.io/serveur-mcp\ndocs: https://outil.io/api-webhooks\nsummary: >-\n  No REST reference or OpenAPI is published. The docs describe project-scoped API keys (created in\n  Paramètres → API & MCP, role read-only / editor / administrator / owner, shown once, revocable immediately)\n  used for API calls and the MCP server as Authorization Bearer outil_..., OAuth for MCP clients (user picks\n  project and access level, capped at their own role, refreshed automatically), per-endpoint secrets for inbound\n  workflow webhooks and external forms (Bearer header or secret embedded in the URL), and an HMAC signature\n  (Outil-Signature) on outbound Pay webhooks.\nschemes:\n- name: api-key-bearer\n  type: http\n  scheme: bearer\n  surface: [MCP server, API calls]\n  format: 'Authorization: Bearer outil_…'\n  roles: [lecture seule, éditeur, administrateur, propriétaire]\n  evidence: \"créez une clé dans Paramètres → API & MCP\
  \ et transmettez-la dans l’en-tête Authorization: Bearer outil_…. La clé a un rôle (lecture seule, éditeur, administrateur ou propriétaire)\"\n  source: https://outil.io/serveur-mcp\n- name: oauth2-mcp\n  type: oauth2\n  surface: [MCP server]\n  evidence: \"Avec OAuth, votre client ouvre Outil : vous choisissez le projet et le niveau d’accès, limité à votre propre rôle. L’accès se renouvelle tout seul tant qu’il sert.\"\n  source: https://outil.io/serveur-mcp\n  note: Flow type, endpoints and scopes are not documented on the page (the MCP registry record mentions scope mcp).\n- name: webhook-secret\n  type: apiKey\n  surface: [workflow webhook, external form]\n  in: header or URL\n  evidence: \"Le secret, montré une seule fois, se place dans l’en-tête Authorization: Bearer ou dans l’adresse directe.\"\n  source: https://outil.io/api-webhooks\n- name: pay-webhook-signature\n  type: hmac-signature\n  direction: outbound\n  header: Outil-Signature\n  evidence: \"Webhook Pay signé Signature\
  \ HMAC, identifiant d’événement et relance.\"\n  source: https://outil.io/api-webhooks\n"
source_yaml_url: https://artifacts.apis.io/outil-io/authentication/outil-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Marketing
- CRM
- Website Builder
- Email Marketing
- Marketing Automation
- Payments
- MCP
- Webhooks
- French
---
