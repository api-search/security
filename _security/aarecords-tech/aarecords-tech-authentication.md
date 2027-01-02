---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aarecords-tech-account-utilities-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Account & Utilities API
  slug: aarecords-tech-account-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-account-utilities-api-openapi.yml
- filename: aarecords-tech-advanced-lore-engine-scenes-episodes-arcs-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Advanced Lore Engine (Scenes / Episodes / Arcs) API
  slug: aarecords-tech-advanced-lore-engine-scenes-episodes-arcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-advanced-lore-engine-scenes-episodes-arcs-api-openapi.yml
- filename: aarecords-tech-ask-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Ask API
  slug: aarecords-tech-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-ask-api-openapi.yml
- filename: aarecords-tech-autocomplete-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Autocomplete API
  slug: aarecords-tech-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-autocomplete-api-openapi.yml
- filename: aarecords-tech-character-visuals-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Character Visuals API
  slug: aarecords-tech-character-visuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-character-visuals-api-openapi.yml
- filename: aarecords-tech-contributions-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Contributions API
  slug: aarecords-tech-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-contributions-api-openapi.yml
- filename: aarecords-tech-full-llms-txt-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Full Llms.txt API
  slug: aarecords-tech-full-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-full-llms-txt-api-openapi.yml
- filename: aarecords-tech-health-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Health API
  slug: aarecords-tech-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-health-api-openapi.yml
- filename: aarecords-tech-llms-full-txt-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Llms Full.txt API
  slug: aarecords-tech-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-llms-full-txt-api-openapi.yml
- filename: aarecords-tech-llms-txt-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Llms.txt API
  slug: aarecords-tech-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-llms-txt-api-openapi.yml
- filename: aarecords-tech-recommend-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Recommend API
  slug: aarecords-tech-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-recommend-api-openapi.yml
- filename: aarecords-tech-resolve-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Resolve API
  slug: aarecords-tech-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-resolve-api-openapi.yml
- filename: aarecords-tech-search-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Search API
  slug: aarecords-tech-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-search-api-openapi.yml
- filename: aarecords-tech-stats-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Stats API
  slug: aarecords-tech-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-stats-api-openapi.yml
- filename: aarecords-tech-suggest-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Suggest API
  slug: aarecords-tech-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-suggest-api-openapi.yml
- filename: aarecords-tech-utility-api-openapi.yml
  format: yaml
  label: Anime Akashic Records Utility API
  slug: aarecords-tech-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aarecords-tech/openapi/aarecords-tech-utility-api-openapi.yml
auth_types:
- apiKey
- http-bearer
description: Authentication methods for Anime Akashic Records (AAR)
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Anime Akashic Records Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anime Akashic Records secures its APIs with apiKey and http-bearer across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Anime Akashic Records
provider_slug: aarecords-tech
scheme_count: 3
schemes:
- evidence: 'HTTP Request Header (Recommended for REST & MCP HTTP POST):

    ```http

    X-API-Key: <YOUR_API_KEY>

    ```'
  header: X-API-Key
  how_to_obtain: Use the provided free tier key `aar_free_access` or obtain a dedicated key via the registration process described in Tier 2.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'RFC 6750 Bearer Authorization Header:

    ```http

    Authorization: Bearer <YOUR_API_KEY>

    ```'
  header: Authorization
  how_to_obtain: Use the provided free tier key `aar_free_access` or obtain a dedicated key via the registration process described in Tier 2.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'Query Parameter (For SSE Handshakes):

    ```http

    GET https://mcp.aarecords.tech/sse?api_key=<YOUR_API_KEY>

    ```'
  how_to_obtain: Use the provided free tier key `aar_free_access` or obtain a dedicated key via the registration process described in Tier 2.
  location: query
  name: api_key
  type: apiKey
slug: aarecords-tech-authentication
source_filename: aarecords-tech-authentication.yml
source_heading: Authentication Profile
source_url: https://aarecords.tech/auth.md
source_yaml: "generated: '2026-12-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aarecords.tech/auth.md\nsources:\n- https://aarecords.tech/auth.md\ndescription: Authentication methods for Anime Akashic Records (AAR)\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'HTTP Request Header (Recommended for REST & MCP HTTP POST):\n\n    ```http\n\n    X-API-Key: <YOUR_API_KEY>\n\n    ```'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Use the provided free tier key `aar_free_access` or obtain a dedicated key via the registration process described in Tier 2.\n- type: http-bearer\n  name: Authorization\n  evidence: 'RFC 6750 Bearer Authorization Header:\n\n    ```http\n\n    Authorization: Bearer <YOUR_API_KEY>\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Use the provided free tier key `aar_free_access` or obtain a dedicated key via the registration process described in Tier 2.\n- type: apiKey\n  name: api_key\n\
  \  evidence: 'Query Parameter (For SSE Handshakes):\n\n    ```http\n\n    GET https://mcp.aarecords.tech/sse?api_key=<YOUR_API_KEY>\n\n    ```'\n  location: query\n  how_to_obtain: Use the provided free tier key `aar_free_access` or obtain a dedicated key via the registration process described in Tier 2.\ndocs: https://aarecords.tech/auth.md\n"
source_yaml_url: https://artifacts.apis.io/aarecords-tech/authentication/aarecords-tech-authentication.yml
summary_line: apiKey/http-bearer · 3 schemes
tags:
- Company
- Anime
- API
- Search
- Recommendation
- Semantic
- Catalog
- MCP
---
