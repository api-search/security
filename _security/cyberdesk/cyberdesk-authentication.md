---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cyberdesk-computer-api-openapi.yml
  format: yaml
  label: Cyberdesk Computer API
  slug: cyberdesk-computer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-computer-api-openapi.yml
- filename: cyberdesk-connections-api-openapi.yml
  format: yaml
  label: Cyberdesk Connections API
  slug: cyberdesk-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-connections-api-openapi.yml
- filename: cyberdesk-cyberdesk-cloud-api-openapi.yml
  format: yaml
  label: Cyberdesk Cyberdesk Cloud API
  slug: cyberdesk-cyberdesk-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-cyberdesk-cloud-api-openapi.yml
- filename: cyberdesk-cyberdriver-auth-api-openapi.yml
  format: yaml
  label: Cyberdesk Cyberdriver Auth API
  slug: cyberdesk-cyberdriver-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-cyberdriver-auth-api-openapi.yml
- filename: cyberdesk-health-api-openapi.yml
  format: yaml
  label: Cyberdesk Health API
  slug: cyberdesk-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-health-api-openapi.yml
- filename: cyberdesk-machines-api-openapi.yml
  format: yaml
  label: Cyberdesk Machines API
  slug: cyberdesk-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-machines-api-openapi.yml
- filename: cyberdesk-model-configurations-api-openapi.yml
  format: yaml
  label: Cyberdesk Model Configurations API
  slug: cyberdesk-model-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-model-configurations-api-openapi.yml
- filename: cyberdesk-pools-api-openapi.yml
  format: yaml
  label: Cyberdesk Pools API
  slug: cyberdesk-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-pools-api-openapi.yml
- filename: cyberdesk-provider-credentials-api-openapi.yml
  format: yaml
  label: Cyberdesk Provider Credentials API
  slug: cyberdesk-provider-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-provider-credentials-api-openapi.yml
- filename: cyberdesk-request-logs-api-openapi.yml
  format: yaml
  label: Cyberdesk Request Logs API
  slug: cyberdesk-request-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-request-logs-api-openapi.yml
- filename: cyberdesk-run-attachments-api-openapi.yml
  format: yaml
  label: Cyberdesk Run Attachments API
  slug: cyberdesk-run-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-run-attachments-api-openapi.yml
- filename: cyberdesk-runs-api-openapi.yml
  format: yaml
  label: Cyberdesk Runs API
  slug: cyberdesk-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-runs-api-openapi.yml
- filename: cyberdesk-trajectories-api-openapi.yml
  format: yaml
  label: Cyberdesk Trajectories API
  slug: cyberdesk-trajectories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-trajectories-api-openapi.yml
- filename: cyberdesk-usage-api-openapi.yml
  format: yaml
  label: Cyberdesk Usage API
  slug: cyberdesk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-usage-api-openapi.yml
- filename: cyberdesk-workflow-tag-groups-api-openapi.yml
  format: yaml
  label: Cyberdesk Workflow Tag Groups API
  slug: cyberdesk-workflow-tag-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-workflow-tag-groups-api-openapi.yml
- filename: cyberdesk-workflow-tags-api-openapi.yml
  format: yaml
  label: Cyberdesk Workflow Tags API
  slug: cyberdesk-workflow-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-workflow-tags-api-openapi.yml
- filename: cyberdesk-workflows-api-openapi.yml
  format: yaml
  label: Cyberdesk Workflows API
  slug: cyberdesk-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberdesk/openapi/cyberdesk-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cyberdesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cyberdesk secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Cyberdesk
provider_slug: cyberdesk
scheme_count: 1
schemes:
- credential: organization API key (the Cyberdriver CLI docs describe --secret as "Cyberdesk organization API key.")
  description: Most API endpoints require authentication using Bearer tokens. Include your API key in the Authorization header. You can find your API key in the Cyberdesk Dashboard under Settings.
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/cyberdesk-openapi.yml
  - https://docs.cyberdesk.io/api-reference/introduction.md
  type: http
slug: cyberdesk-authentication
source_filename: cyberdesk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://docs.cyberdesk.io/api-reference/introduction.md\ndocs: https://docs.cyberdesk.io/api-reference/introduction\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  description: Most API endpoints require authentication using Bearer tokens. Include your API key in the Authorization header. You can find your API key in the Cyberdesk Dashboard under Settings.\n  credential: organization API key (the Cyberdriver CLI docs describe --secret as \"Cyberdesk organization API key.\")\n  sources:\n  - openapi/cyberdesk-openapi.yml\n  - https://docs.cyberdesk.io/api-reference/introduction.md\nunauthenticated:\n- /v1/health\n- /v1/health/db\nnote: The spec also contains Cyberdriver-auth (OIDC / RustDesk-compatible) endpoints used by the Cyberdriver desktop client; they are not documented as a customer authentication method\
  \ and were not called.\n"
source_yaml_url: https://artifacts.apis.io/cyberdesk/authentication/cyberdesk-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Computer Use Agents
- Desktop Automation
- Artificial Intelligence
- Robotic Process Automation
- Windows
- Workflow Automation
---
