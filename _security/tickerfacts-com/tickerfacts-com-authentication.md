---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tickerfacts-com-companies-api-openapi.yml
  format: yaml
  label: TickerFacts Companies API
  slug: tickerfacts-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-companies-api-openapi.yml
- filename: tickerfacts-com-counties-api-openapi.yml
  format: yaml
  label: TickerFacts Counties API
  slug: tickerfacts-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-counties-api-openapi.yml
- filename: tickerfacts-com-economy-api-openapi.yml
  format: yaml
  label: TickerFacts Economy API
  slug: tickerfacts-com-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-economy-api-openapi.yml
- filename: tickerfacts-com-evidence-api-openapi.yml
  format: yaml
  label: TickerFacts Evidence API
  slug: tickerfacts-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-evidence-api-openapi.yml
- filename: tickerfacts-com-feedback-api-openapi.yml
  format: yaml
  label: TickerFacts Feedback API
  slug: tickerfacts-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-feedback-api-openapi.yml
- filename: tickerfacts-com-keys-api-openapi.yml
  format: yaml
  label: TickerFacts Keys API
  slug: tickerfacts-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-keys-api-openapi.yml
- filename: tickerfacts-com-refresh-api-openapi.yml
  format: yaml
  label: TickerFacts Refresh API
  slug: tickerfacts-com-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-refresh-api-openapi.yml
- filename: tickerfacts-com-research-api-openapi.yml
  format: yaml
  label: TickerFacts Research API
  slug: tickerfacts-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-research-api-openapi.yml
- filename: tickerfacts-com-screen-api-openapi.yml
  format: yaml
  label: TickerFacts Screen API
  slug: tickerfacts-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-screen-api-openapi.yml
- filename: tickerfacts-com-search-api-openapi.yml
  format: yaml
  label: TickerFacts Search API
  slug: tickerfacts-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-search-api-openapi.yml
- filename: tickerfacts-com-valuation-api-openapi.yml
  format: yaml
  label: TickerFacts Valuation API
  slug: tickerfacts-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-valuation-api-openapi.yml
- filename: tickerfacts-com-watchlist-api-openapi.yml
  format: yaml
  label: TickerFacts Watchlist API
  slug: tickerfacts-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerfacts-com/openapi/tickerfacts-com-watchlist-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TickerFacts Authentication
name_suffix: Authentication
oauth_flows: []
overview: TickerFacts secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TickerFacts
provider_slug: tickerfacts-com
scheme_count: 1
schemes:
- description: Optional free API key (tfk_...), emailed from POST /api/v1/keys. Raises the agent-surface rate limit; everything also works without one.
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/tickerfacts-com-openapi.json
  type: http
slug: tickerfacts-com-authentication
source_filename: tickerfacts-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tickerfacts-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: Optional free API key (tfk_...), emailed from POST /api/v1/keys. Raises the agent-surface\n    rate limit; everything also works without one.\n  sources:\n  - openapi/tickerfacts-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tickerfacts-com/authentication/tickerfacts-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- SEC
- Fundamentals
- Data
- Company
---
