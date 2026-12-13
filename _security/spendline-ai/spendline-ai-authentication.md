---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spendline-ai-budgets-api-openapi.yml
  format: yaml
  label: Spendline Budgets API
  slug: spendline-ai-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-budgets-api-openapi.yml
- filename: spendline-ai-connect-api-openapi.yml
  format: yaml
  label: Spendline Connect API
  slug: spendline-ai-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-connect-api-openapi.yml
- filename: spendline-ai-discovery-api-openapi.yml
  format: yaml
  label: Spendline Discovery API
  slug: spendline-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-discovery-api-openapi.yml
- filename: spendline-ai-onboarding-api-openapi.yml
  format: yaml
  label: Spendline Onboarding API
  slug: spendline-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-onboarding-api-openapi.yml
- filename: spendline-ai-policies-api-openapi.yml
  format: yaml
  label: Spendline Policies API
  slug: spendline-ai-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-policies-api-openapi.yml
- filename: spendline-ai-proxy-api-openapi.yml
  format: yaml
  label: Spendline Proxy API
  slug: spendline-ai-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-proxy-api-openapi.yml
- filename: spendline-ai-rerouting-api-openapi.yml
  format: yaml
  label: Spendline Rerouting API
  slug: spendline-ai-rerouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-rerouting-api-openapi.yml
- filename: spendline-ai-verification-api-openapi.yml
  format: yaml
  label: Spendline Verification API
  slug: spendline-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-verification-api-openapi.yml
auth_types: []
description: Spendline authentication uses an API key sent in a custom header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Spendline Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spendline declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Spendline
provider_slug: spendline-ai
scheme_count: 1
schemes:
- evidence: 'Send these on every routed call:


    ```

    x-spendline-key:   $SPENDLINE_API_KEY

    ```'
  header: x-spendline-key
  how_to_obtain: Set the environment variable SPENDLINE_API_KEY (provided after onboarding) and include its value in the `x-spendline-key` header on each request.
  location: header
  name: Spendline API Key
  type: apiKey
slug: spendline-ai-authentication
source_filename: spendline-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.spendline.ai/agents/quickstart.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.spendline.ai/agents/quickstart.md\nsources:\n- https://www.spendline.ai/agents/quickstart.md\n- https://www.spendline.ai/agents/onboarding.md\ndescription: Spendline authentication uses an API key sent in a custom header.\nschemes:\n- type: apiKey\n  name: Spendline API Key\n  evidence: 'Send these on every routed call:\n\n\n    ```\n\n    x-spendline-key:   $SPENDLINE_API_KEY\n\n    ```'\n  location: header\n  header: x-spendline-key\n  how_to_obtain: Set the environment variable SPENDLINE_API_KEY (provided after onboarding) and include its value in the `x-spendline-key` header\n    on each request.\nnote: No OAuth2, HTTP bearer, or other authentication schemes are documented on the provided pages.\ndocs: https://www.spendline.ai/agents/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/spendline-ai/authentication/spendline-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- FinOps
- B2B
- Cost Management
- Software-as-a-Service
---
