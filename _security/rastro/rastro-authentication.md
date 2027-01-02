---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rastro-activities-api-openapi.yml
  format: yaml
  label: Rastro Activities API
  slug: rastro-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-activities-api-openapi.yml
- filename: rastro-catalog-activities-api-openapi.yml
  format: yaml
  label: Rastro Catalog Activities API
  slug: rastro-catalog-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-activities-api-openapi.yml
- filename: rastro-catalog-schemas-api-openapi.yml
  format: yaml
  label: Rastro Catalog Schemas API
  slug: rastro-catalog-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-schemas-api-openapi.yml
- filename: rastro-catalog-snapshots-api-openapi.yml
  format: yaml
  label: Rastro Catalog Snapshots API
  slug: rastro-catalog-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-snapshots-api-openapi.yml
- filename: rastro-catalog-taxonomies-api-openapi.yml
  format: yaml
  label: Rastro Catalog Taxonomies API
  slug: rastro-catalog-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-taxonomies-api-openapi.yml
- filename: rastro-catalogs-api-openapi.yml
  format: yaml
  label: Rastro Catalogs API
  slug: rastro-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalogs-api-openapi.yml
- filename: rastro-enrich-api-openapi.yml
  format: yaml
  label: Rastro Enrich API
  slug: rastro-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-enrich-api-openapi.yml
- filename: rastro-flows-api-openapi.yml
  format: yaml
  label: Rastro Flows API
  slug: rastro-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-flows-api-openapi.yml
auth_types: []
description: Rastro uses an API key presented as a Bearer token in the Authorization header. An optional organization header can also be sent.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rastro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rastro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rastro
provider_slug: rastro
scheme_count: 2
schemes:
- evidence: 'Include it in every request:


    ```bash theme={null}

    Authorization: Bearer rastro_pk_...

    ```'
  header: Authorization
  how_to_obtain: Get your API key from https://dashboard.rastro.ai/settings/api-keys.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: 'Include the organization header when you know the organization ID:


    ```bash theme={null}

    X-Organization-Id: org_...

    ```'
  header: X-Organization-Id
  how_to_obtain: null
  location: header
  name: Organization ID (optional)
  note: 'Docs: "If you omit X-Organization-Id, Rastro falls back to the API key or user''s primary organization when it can resolve one."'
  type: apiKey
slug: rastro-authentication
source_filename: rastro-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rastro.ai/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rastro.ai/authentication.md\nsources:\n- https://docs.rastro.ai/authentication.md\n- https://docs.rastro.ai/quickstart.md\n- https://docs.rastro.ai/enrich/quickstart.md\n- https://docs.rastro.ai/flows/quickstart.md\ndescription: Rastro uses an API key presented as a Bearer token in the Authorization header. An optional organization header can also be sent.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Include it in every request:\n\n\n    ```bash theme={null}\n\n    Authorization: Bearer rastro_pk_...\n\n    ```'\n  location: header\n  header: Authorization\n  how_to_obtain: Get your API key from https://dashboard.rastro.ai/settings/api-keys.\n- type: apiKey\n  name: Organization ID (optional)\n  evidence: 'Include the organization header when you know the organization ID:\n\n\n    ```bash theme={null}\n\n    X-Organization-Id: org_...\n\n    ```'\n\
  \  location: header\n  header: X-Organization-Id\n  how_to_obtain: null\n  note: 'Docs: \"If you omit X-Organization-Id, Rastro falls back to the API key or user''s primary organization when it can resolve one.\"'\nnote: No OAuth2 flows are documented.\ndocs: https://docs.rastro.ai/authentication.md\ncredential_prefix: rastro_pk_\n"
source_yaml_url: https://artifacts.apis.io/rastro/authentication/rastro-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Product Data
- Catalog Management
- Data Enrichment
- Artificial Intelligence
- Product Information Management
- E-Commerce
- MCP
---
