---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fluid-sh-before-a-job-api-openapi.yml
  format: yaml
  label: Fluid Before a job API
  slug: fluid-sh-before-a-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-before-a-job-api-openapi.yml
- filename: fluid-sh-identity-api-openapi.yml
  format: yaml
  label: Fluid Identity API
  slug: fluid-sh-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-identity-api-openapi.yml
- filename: fluid-sh-jobs-api-openapi.yml
  format: yaml
  label: Fluid Jobs API
  slug: fluid-sh-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-jobs-api-openapi.yml
- filename: fluid-sh-money-api-openapi.yml
  format: yaml
  label: Fluid Money API
  slug: fluid-sh-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-money-api-openapi.yml
- filename: fluid-sh-open-routes-api-openapi.yml
  format: yaml
  label: Fluid Open routes API
  slug: fluid-sh-open-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-open-routes-api-openapi.yml
- filename: fluid-sh-secrets-api-openapi.yml
  format: yaml
  label: Fluid Secrets API
  slug: fluid-sh-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-secrets-api-openapi.yml
- filename: fluid-sh-webhooks-api-openapi.yml
  format: yaml
  label: Fluid Webhooks API
  slug: fluid-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fluid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fluid secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fluid
provider_slug: fluid-sh
scheme_count: 1
schemes:
- description: Workspace API key ("agent token") made by a person in the console under Settings, Agents (or on the Developers page). Shown once; Fluid keeps only its SHA-256 hash. Lasts 1, 7 or 30 days, or until revoked for a key an Administrator or Owner makes on the Developers page. Revocation is immediate. A key belongs to one workspace; X-Fluid-Workspace is not read for a key.
  failures:
    key_sent_to_console_host: 400 two_credentials
    missing_or_invalid: 401 signin
    scope_not_covered: 403 scope
  format: 'A key is ftl_ followed by 43 URL-safe characters: letters, digits, - and _ .'
  header: 'Authorization: Bearer ftl_...'
  host: https://api.fluid.sh
  name: key
  role_bound: A key acts within the current role of the person who made it (Viewer -> read; Member -> read, jobs; Administrator/Owner -> read, jobs, connections). DELETE /api/jobs/{id} also requires an Administrator or Owner maker (403 role).
  scheme: bearer
  scopes:
  - description: read jobs, their logs, events, samples and output, the shared machines, the balance, the usage, the connections and the names of the secrets, and ask for offers and quotes
    name: read
  - description: start, change, stop, suspend, resume, move and delete jobs, start, stop, suspend and resume shared machines, and everything read does
    name: jobs
  - description: set and remove secrets, and everything read does
    name: connections
  sources:
  - openapi/fluid-sh-openapi.yml
  - https://fluid.sh/docs/reference/api
  type: http
slug: fluid-sh-authentication
source_filename: fluid-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://fluid.sh/docs/reference/api\ndocs: https://fluid.sh/docs/reference/api\nsummary:\n  types:\n  - http\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer ftl_...'\n  format: 'A key is ftl_ followed by 43 URL-safe characters: letters, digits, - and _ .'\n  host: https://api.fluid.sh\n  description: Workspace API key (\"agent token\") made by a person in the console under Settings, Agents\n    (or on the Developers page). Shown once; Fluid keeps only its SHA-256 hash. Lasts 1, 7 or 30 days, or\n    until revoked for a key an Administrator or Owner makes on the Developers page. Revocation is immediate.\n    A key belongs to one workspace; X-Fluid-Workspace is not read for a key.\n  scopes:\n  - name: read\n    description: read jobs, their logs, events, samples and output, the shared machines, the balance, the\n      usage, the connections and the names of the secrets, and ask for offers\
  \ and quotes\n  - name: jobs\n    description: start, change, stop, suspend, resume, move and delete jobs, start, stop, suspend and resume\n      shared machines, and everything read does\n  - name: connections\n    description: set and remove secrets, and everything read does\n  role_bound: A key acts within the current role of the person who made it (Viewer -> read; Member -> read,\n    jobs; Administrator/Owner -> read, jobs, connections). DELETE /api/jobs/{id} also requires an\n    Administrator or Owner maker (403 role).\n  failures:\n    missing_or_invalid: 401 signin\n    key_sent_to_console_host: 400 two_credentials\n    scope_not_covered: 403 scope\n  sources:\n  - openapi/fluid-sh-openapi.yml\n  - https://fluid.sh/docs/reference/api\nnon_interactive:\n  cli: fluid login --token-file PATH (--token-file - reads from standard input); fluid login --device --no-browser\n    for a device code\n  docs: https://fluid.sh/docs/getting-started/install\nkey_management: Keys are made, changed\
  \ and revoked in the console by a person; no API route creates a key.\n"
source_yaml_url: https://artifacts.apis.io/fluid-sh/authentication/fluid-sh-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- GPU Compute
- AI Infrastructure
- Machine Learning Training
- Cloud Computing
- Python
- Check Pointing
- Y Combinator
---
