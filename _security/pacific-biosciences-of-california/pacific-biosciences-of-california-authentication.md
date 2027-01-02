---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pacific-biosciences-of-california-smrt-link-api-openapi.yml
  format: yaml
  label: Pacific Biosciences of California Smrt Link API
  slug: pacific-biosciences-of-california-smrt-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacific-biosciences-of-california/openapi/pacific-biosciences-of-california-smrt-link-api-openapi.yml
- filename: pacific-biosciences-of-california-status-api-openapi.yml
  format: yaml
  label: Pacific Biosciences of California Status API
  slug: pacific-biosciences-of-california-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacific-biosciences-of-california/openapi/pacific-biosciences-of-california-status-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pacific Biosciences of California Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pacific Biosciences of California declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pacific Biosciences of California
provider_slug: pacific-biosciences-of-california
scheme_count: 2
schemes:
- applies_to: SMRT Link (on-premises) via the HTTPS API gateway https://{dnsName}:8243/SMRTLink/1.0.0
  bearer_header: 'Authorization: Bearer <access_token>'
  client_authentication: 'Authorization: Basic header on the token request'
  flow: password
  identity_provider: Keycloak (gateway = NGINX + KrakenD + Keycloak)
  name: smrt-link-gateway-oauth2
  note: 'Documented as a two-step process: request an access token with username/password and scopes, then call the gateway with the bearer token; refresh with grant_type=refresh_token. Port 9091 services are restricted to localhost clients from SMRT Link v25.'
  refresh: true
  revocation_url: https://{dnsName}:8243/revoke
  token_lifetime_seconds: 7200
  token_url: https://{dnsName}:8243/token
  type: oauth2
- applies_to: SMRT Link Cloud https://smrtlink-api.sl.pacbcloud.com
  evidence: X-API-Key required header parameter on every operation of https://smrtlink.pacbcloud.com/docs/services/smrtlink_swagger.json
  header: X-API-Key
  in: header
  name: smrt-link-cloud-api-key
  provisioning: Created in the SMRT Link Cloud GUI under Settings > API keys; shown once at creation; keys can be enabled, disabled, deleted, edited and regenerated.
  type: apiKey
slug: pacific-biosciences-of-california-authentication
source_filename: pacific-biosciences-of-california-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Pacific Biosciences of California authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.pacb.com/wp-content/uploads/SMRT-Link-API-use-cases.pdf\ndocs: https://smrtlink.how/latest/administer/api/\nschemes:\n- name: smrt-link-gateway-oauth2\n  type: oauth2\n  flow: password\n  applies_to: SMRT Link (on-premises) via the HTTPS API gateway https://{dnsName}:8243/SMRTLink/1.0.0\n  token_url: https://{dnsName}:8243/token\n  revocation_url: https://{dnsName}:8243/revoke\n  refresh: true\n  token_lifetime_seconds: 7200\n  bearer_header: 'Authorization: Bearer <access_token>'\n  client_authentication: 'Authorization: Basic header on the token request'\n  identity_provider: Keycloak (gateway = NGINX + KrakenD + Keycloak)\n  note: 'Documented as a two-step process: request an access token with username/password and scopes, then call the gateway with the bearer token; refresh with grant_type=refresh_token. Port 9091 services are restricted to localhost clients\
  \ from SMRT Link v25.'\n- name: smrt-link-cloud-api-key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: SMRT Link Cloud https://smrtlink-api.sl.pacbcloud.com\n  provisioning: Created in the SMRT Link Cloud GUI under Settings > API keys; shown once at creation; keys can be enabled, disabled, deleted, edited and regenerated.\n  evidence: X-API-Key required header parameter on every operation of https://smrtlink.pacbcloud.com/docs/services/smrtlink_swagger.json\nspec_gap: 'The Swagger 2.0 contract declares security [{\"<stack_name>-api-auth\": []}] on every operation but defines no securityDefinitions.'\n"
source_yaml_url: https://artifacts.apis.io/pacific-biosciences-of-california/authentication/pacific-biosciences-of-california-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Genomics
- DNA Sequencing
- Bioinformatics
- Life Sciences
- Laboratory Automation
- Research Tools
---
