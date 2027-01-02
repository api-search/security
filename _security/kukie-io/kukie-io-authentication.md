---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kukie-io-accessibility-widget-api-openapi.yml
  format: yaml
  label: Kukie.io Accessibility widget API
  slug: kukie-io-accessibility-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-accessibility-widget-api-openapi.yml
- filename: kukie-io-account-api-openapi.yml
  format: yaml
  label: Kukie.io Account API
  slug: kukie-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-account-api-openapi.yml
- filename: kukie-io-banner-api-openapi.yml
  format: yaml
  label: Kukie.io Banner API
  slug: kukie-io-banner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-banner-api-openapi.yml
- filename: kukie-io-consent-api-openapi.yml
  format: yaml
  label: Kukie.io Consent API
  slug: kukie-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-consent-api-openapi.yml
- filename: kukie-io-cookies-api-openapi.yml
  format: yaml
  label: Kukie.io Cookies API
  slug: kukie-io-cookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-cookies-api-openapi.yml
- filename: kukie-io-events-api-openapi.yml
  format: yaml
  label: Kukie.io Events API
  slug: kukie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-events-api-openapi.yml
- filename: kukie-io-kukie-io-api-api-openapi.yml
  format: yaml
  label: Kukie.io Kukie.io API
  slug: kukie-io-kukie-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-kukie-io-api-api-openapi.yml
- filename: kukie-io-openapi-json-api-openapi.yml
  format: yaml
  label: Kukie.io Openapi.json API
  slug: kukie-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-openapi-json-api-openapi.yml
- filename: kukie-io-region-rules-api-openapi.yml
  format: yaml
  label: Kukie.io Region rules API
  slug: kukie-io-region-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-region-rules-api-openapi.yml
- filename: kukie-io-scan-reports-api-openapi.yml
  format: yaml
  label: Kukie.io Scan reports API
  slug: kukie-io-scan-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-scan-reports-api-openapi.yml
- filename: kukie-io-scans-api-openapi.yml
  format: yaml
  label: Kukie.io Scans API
  slug: kukie-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-scans-api-openapi.yml
- filename: kukie-io-sites-api-openapi.yml
  format: yaml
  label: Kukie.io Sites API
  slug: kukie-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-sites-api-openapi.yml
- filename: kukie-io-webhooks-api-openapi.yml
  format: yaml
  label: Kukie.io Webhooks API
  slug: kukie-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kukie-io/openapi/kukie-io-webhooks-api-openapi.yml
auth_types: []
description: Authentication for the Kukie.io API uses an API key sent as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kukie.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kukie.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kukie.io
provider_slug: kukie-io
scheme_count: 1
schemes:
- evidence: 'Send the key in the Authorization header: Authorization: Bearer kk_live_...'
  header: Authorization
  how_to_obtain: Create or roll a key in the organisation settings; a key starts with kk_live_ and is up to 128 characters.
  location: header
  name: API Key
  type: http-bearer
slug: kukie-io-authentication
source_filename: kukie-io-authentication.yml
source_heading: Authentication Profile
source_url: https://kukie.io/docs/developers/keys-and-permissions
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kukie.io/docs/developers/keys-and-permissions\nsources:\n- https://kukie.io/docs/developers/keys-and-permissions\n- https://kukie.io/docs/getting-started/create-account-add-site\n- https://kukie.io/docs/getting-started/install-cookie-banner\n- https://kukie.io/docs/getting-started/run-first-cookie-scan\ndescription: Authentication for the Kukie.io API uses an API key sent as a bearer token.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send the key in the Authorization header: Authorization: Bearer kk_live_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create or roll a key in the organisation settings; a key starts with kk_live_ and is up to 128 characters.\ndocs: https://kukie.io/docs/developers/keys-and-permissions\n"
source_yaml_url: https://artifacts.apis.io/kukie-io/authentication/kukie-io-authentication.yml
summary_line: 1 scheme
tags:
- Cookie Consent
- GDPR
- CCPA
- Consent Management
- Privacy
- Cookie Scanner
- Analytics
---
