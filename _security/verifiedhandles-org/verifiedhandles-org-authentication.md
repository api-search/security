---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verifiedhandles-org-about-the-api-api-openapi.yml
  format: yaml
  label: Verified Handles About the API
  slug: verifiedhandles-org-about-the-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-about-the-api-api-openapi.yml
- filename: verifiedhandles-org-applying-for-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Applying for an entry API
  slug: verifiedhandles-org-applying-for-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-applying-for-an-entry-api-openapi.yml
- filename: verifiedhandles-org-claiming-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Claiming an entry API
  slug: verifiedhandles-org-claiming-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-claiming-an-entry-api-openapi.yml
- filename: verifiedhandles-org-connecting-an-app-api-openapi.yml
  format: yaml
  label: Verified Handles Connecting an app API
  slug: verifiedhandles-org-connecting-an-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-connecting-an-app-api-openapi.yml
- filename: verifiedhandles-org-contributing-api-openapi.yml
  format: yaml
  label: Verified Handles Contributing API
  slug: verifiedhandles-org-contributing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-contributing-api-openapi.yml
- filename: verifiedhandles-org-creating-entries-api-openapi.yml
  format: yaml
  label: Verified Handles Creating entries API
  slug: verifiedhandles-org-creating-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-creating-entries-api-openapi.yml
- filename: verifiedhandles-org-drafts-api-openapi.yml
  format: yaml
  label: Verified Handles Drafts API
  slug: verifiedhandles-org-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-drafts-api-openapi.yml
- filename: verifiedhandles-org-entries-api-openapi.yml
  format: yaml
  label: Verified Handles Entries API
  slug: verifiedhandles-org-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-entries-api-openapi.yml
- filename: verifiedhandles-org-entry-manager-api-openapi.yml
  format: yaml
  label: Verified Handles Entry manager API
  slug: verifiedhandles-org-entry-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-entry-manager-api-openapi.yml
- filename: verifiedhandles-org-history-api-openapi.yml
  format: yaml
  label: Verified Handles History API
  slug: verifiedhandles-org-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-history-api-openapi.yml
- filename: verifiedhandles-org-proposing-changes-api-openapi.yml
  format: yaml
  label: Verified Handles Proposing changes API
  slug: verifiedhandles-org-proposing-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-proposing-changes-api-openapi.yml
- filename: verifiedhandles-org-reporting-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Reporting an entry API
  slug: verifiedhandles-org-reporting-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-reporting-an-entry-api-openapi.yml
- filename: verifiedhandles-org-search-api-openapi.yml
  format: yaml
  label: Verified Handles Search API
  slug: verifiedhandles-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-search-api-openapi.yml
- filename: verifiedhandles-org-the-app-api-openapi.yml
  format: yaml
  label: Verified Handles The app API
  slug: verifiedhandles-org-the-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-the-app-api-openapi.yml
- filename: verifiedhandles-org-your-account-api-openapi.yml
  format: yaml
  label: Verified Handles Your account API
  slug: verifiedhandles-org-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-your-account-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Verified Handles Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verified Handles secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Verified Handles
provider_slug: verifiedhandles-org
scheme_count: 1
schemes:
- bearerFormat: vhk_<prefix>_<secret>
  description: 'An API key, made in the console, sent as `Authorization: Bearer vhk_<prefix>_<secret>`. It acts as its holder, never above the role it was made with; a read-only key may only GET. Never send a session cookie with it, and never put it in a query string.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/verifiedhandles-org-openapi.json
  type: http
slug: verifiedhandles-org-authentication
source_filename: verifiedhandles-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/verifiedhandles-org-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: vhk_<prefix>_<secret>\n  description: 'An API key, made in the console, sent as `Authorization: Bearer vhk_<prefix>_<secret>`.\n    It acts as its holder, never above the role it was made with; a read-only key may only GET.\n    Never send a session cookie with it, and never put it in a query string.'\n  sources:\n  - openapi/verifiedhandles-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/verifiedhandles-org/authentication/verifiedhandles-org-authentication.yml
summary_line: http · 1 scheme
tags:
- Directory
- Social Media
- Verification
- Open Data
- Non-Profit
---
