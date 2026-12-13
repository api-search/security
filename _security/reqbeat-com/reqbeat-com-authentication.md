---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reqbeat-com-account-api-openapi.yml
  format: yaml
  label: Reqbeat Account API
  slug: reqbeat-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-account-api-openapi.yml
- filename: reqbeat-com-attribution-api-openapi.yml
  format: yaml
  label: Reqbeat Attribution API
  slug: reqbeat-com-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-attribution-api-openapi.yml
- filename: reqbeat-com-clay-api-openapi.yml
  format: yaml
  label: Reqbeat Clay API
  slug: reqbeat-com-clay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-clay-api-openapi.yml
- filename: reqbeat-com-companies-api-openapi.yml
  format: yaml
  label: Reqbeat Companies API
  slug: reqbeat-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-companies-api-openapi.yml
- filename: reqbeat-com-company-events-api-openapi.yml
  format: yaml
  label: Reqbeat Company Events API
  slug: reqbeat-com-company-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-company-events-api-openapi.yml
- filename: reqbeat-com-events-api-openapi.yml
  format: yaml
  label: Reqbeat Events API
  slug: reqbeat-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-events-api-openapi.yml
- filename: reqbeat-com-jobs-api-openapi.yml
  format: yaml
  label: Reqbeat Jobs API
  slug: reqbeat-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-jobs-api-openapi.yml
- filename: reqbeat-com-keys-api-openapi.yml
  format: yaml
  label: Reqbeat Keys API
  slug: reqbeat-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-keys-api-openapi.yml
- filename: reqbeat-com-markets-api-openapi.yml
  format: yaml
  label: Reqbeat Markets API
  slug: reqbeat-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-markets-api-openapi.yml
- filename: reqbeat-com-migration-import-api-openapi.yml
  format: yaml
  label: Reqbeat Migration Import API
  slug: reqbeat-com-migration-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-migration-import-api-openapi.yml
- filename: reqbeat-com-onboarding-api-openapi.yml
  format: yaml
  label: Reqbeat Onboarding API
  slug: reqbeat-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-onboarding-api-openapi.yml
- filename: reqbeat-com-quickstart-api-openapi.yml
  format: yaml
  label: Reqbeat Quickstart API
  slug: reqbeat-com-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-quickstart-api-openapi.yml
- filename: reqbeat-com-reqs-api-openapi.yml
  format: yaml
  label: Reqbeat Reqs API
  slug: reqbeat-com-reqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-reqs-api-openapi.yml
- filename: reqbeat-com-usage-api-openapi.yml
  format: yaml
  label: Reqbeat Usage API
  slug: reqbeat-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-usage-api-openapi.yml
- filename: reqbeat-com-watches-api-openapi.yml
  format: yaml
  label: Reqbeat Watches API
  slug: reqbeat-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-watches-api-openapi.yml
- filename: reqbeat-com-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Reqbeat Webhook Deliveries API
  slug: reqbeat-com-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-webhook-deliveries-api-openapi.yml
- filename: reqbeat-com-webhooks-api-openapi.yml
  format: yaml
  label: Reqbeat Webhooks API
  slug: reqbeat-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-webhooks-api-openapi.yml
- filename: reqbeat-com-whoami-api-openapi.yml
  format: yaml
  label: Reqbeat Whoami API
  slug: reqbeat-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-whoami-api-openapi.yml
auth_types: []
description: Authentication schemes for Reqbeat API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Reqbeat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reqbeat declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Reqbeat
provider_slug: reqbeat-com
scheme_count: 2
schemes:
- evidence: 'Send it either way — both are equivalent: curl -s ''https://api.reqbeat.com/v1/whoami'' -H "X-API-Key: $REQBEAT_API_KEY"'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'curl -s ''https://api.reqbeat.com/v1/whoami'' -H "Authorization: Bearer $REQBEAT_API_KEY"'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
slug: reqbeat-com-authentication
source_filename: reqbeat-com-authentication.yml
source_heading: Authentication Profile
source_url: https://reqbeat.com/docs/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reqbeat.com/docs/authentication\nsources:\n- https://reqbeat.com/docs/authentication\n- https://reqbeat.com/docs\n- https://api.reqbeat.com/docs#/default/quickstart_v1_quickstart_post\n- https://api.reqbeat.com/docs#/default/onboarding_v1_onboarding_get\ndescription: Authentication schemes for Reqbeat API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Send it either way — both are equivalent: curl -s ''https://api.reqbeat.com/v1/whoami'' -H \"X-API-Key: $REQBEAT_API_KEY\"'\n  location: header\n  header: X-API-Key\n- type: http-bearer\n  name: Authorization\n  evidence: 'curl -s ''https://api.reqbeat.com/v1/whoami'' -H \"Authorization: Bearer $REQBEAT_API_KEY\"'\n  location: header\n  header: Authorization\ndocs: https://reqbeat.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/reqbeat-com/authentication/reqbeat-com-authentication.yml
summary_line: 2 schemes
tags:
- Hiring
- Webhook
- Go-To-Market
- Monitoring
---
