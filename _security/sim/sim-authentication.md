---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sim-access-grants-api-openapi.yml
  format: yaml
  label: Sim Access Grants API
  slug: sim-access-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-access-grants-api-openapi.yml
- filename: sim-access-requests-api-openapi.yml
  format: yaml
  label: Sim Access Requests API
  slug: sim-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-access-requests-api-openapi.yml
- filename: sim-audit-logs-api-openapi.yml
  format: yaml
  label: Sim Audit Logs API
  slug: sim-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-audit-logs-api-openapi.yml
- filename: sim-billing-api-openapi.yml
  format: yaml
  label: Sim Billing API
  slug: sim-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-billing-api-openapi.yml
- filename: sim-catalog-api-openapi.yml
  format: yaml
  label: Sim Catalog API
  slug: sim-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-catalog-api-openapi.yml
- filename: sim-credentials-api-openapi.yml
  format: yaml
  label: Sim Credentials API
  slug: sim-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-credentials-api-openapi.yml
- filename: sim-custom-tools-api-openapi.yml
  format: yaml
  label: Sim Custom Tools API
  slug: sim-custom-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-custom-tools-api-openapi.yml
- filename: sim-files-api-openapi.yml
  format: yaml
  label: Sim Files API
  slug: sim-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-files-api-openapi.yml
- filename: sim-knowledge-bases-api-openapi.yml
  format: yaml
  label: Sim Knowledge Bases API
  slug: sim-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-knowledge-bases-api-openapi.yml
- filename: sim-logs-api-openapi.yml
  format: yaml
  label: Sim Logs API
  slug: sim-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-logs-api-openapi.yml
- filename: sim-mcp-servers-api-openapi.yml
  format: yaml
  label: Sim MCP Servers API
  slug: sim-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-mcp-servers-api-openapi.yml
- filename: sim-meta-api-openapi.yml
  format: yaml
  label: Sim Meta API
  slug: sim-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-meta-api-openapi.yml
- filename: sim-organizations-api-openapi.yml
  format: yaml
  label: Sim Organizations API
  slug: sim-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-organizations-api-openapi.yml
- filename: sim-permission-groups-api-openapi.yml
  format: yaml
  label: Sim Permission Groups API
  slug: sim-permission-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-permission-groups-api-openapi.yml
- filename: sim-sandboxes-api-openapi.yml
  format: yaml
  label: Sim Sandboxes API
  slug: sim-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-sandboxes-api-openapi.yml
- filename: sim-secrets-api-openapi.yml
  format: yaml
  label: Sim Secrets API
  slug: sim-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-secrets-api-openapi.yml
- filename: sim-skills-api-openapi.yml
  format: yaml
  label: Sim Skills API
  slug: sim-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-skills-api-openapi.yml
- filename: sim-tables-api-openapi.yml
  format: yaml
  label: Sim Tables API
  slug: sim-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-tables-api-openapi.yml
- filename: sim-workflow-runs-api-openapi.yml
  format: yaml
  label: Sim Workflow Runs API
  slug: sim-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workflow-runs-api-openapi.yml
- filename: sim-workflows-api-openapi.yml
  format: yaml
  label: Sim Workflows API
  slug: sim-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workflows-api-openapi.yml
- filename: sim-workspace-sync-api-openapi.yml
  format: yaml
  label: Sim Workspace Sync API
  slug: sim-workspace-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workspace-sync-api-openapi.yml
- filename: sim-workspaces-api-openapi.yml
  format: yaml
  label: Sim Workspaces API
  slug: sim-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workspaces-api-openapi.yml
auth_types: []
description: Authentication methods for Sim API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sim Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sim declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sim
provider_slug: sim
scheme_count: 2
schemes:
- evidence: Authenticate API requests with a Sim API key, or an OAuth access token when your deployment enables OAuth.
  how_to_obtain: Create and store a key → Open Settings → Sim API keys → Create API key → Copy the key and store it in a server‑side environment variable such as SIM_API_KEY.
  name: Sim API key
  type: apiKey
- authorize_url: https://www.sim.ai/api/auth/oauth2/authorize?client_id=sim-cli&…
  evidence: The CLI opens Sim's sign‑in page and then a consent page naming the Sim CLI and its requested access.
  flows:
  - authorization_code
  how_to_obtain: Run `sim login` → a browser opens Sim's sign‑in page → approve the consent request → the CLI exchanges the one‑time code for tokens.
  name: Sim OAuth
  type: oauth2
slug: sim-authentication
source_filename: sim-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sim.ai/api-reference/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sim.ai/api-reference/authentication\nsources:\n- https://docs.sim.ai/api-reference/authentication\n- https://docs.sim.ai/cli/authentication\n- https://docs.sim.ai/integrations/attio-service-account\n- https://docs.sim.ai/integrations/bamboohr-service-account\ndescription: Authentication methods for Sim API\nschemes:\n- type: apiKey\n  name: Sim API key\n  evidence: Authenticate API requests with a Sim API key, or an OAuth access token when your deployment enables OAuth.\n  how_to_obtain: Create and store a key → Open Settings → Sim API keys → Create API key → Copy the key and store it in a server‑side environment\n    variable such as SIM_API_KEY.\n- type: oauth2\n  name: Sim OAuth\n  evidence: The CLI opens Sim's sign‑in page and then a consent page naming the Sim CLI and its requested access.\n  flows:\n  - authorization_code\n  authorize_url: https://www.sim.ai/api/auth/oauth2/authorize?client_id=sim-cli&…\n\
  \  how_to_obtain: Run `sim login` → a browser opens Sim's sign‑in page → approve the consent request → the CLI exchanges the one‑time code for\n    tokens.\ndocs: https://docs.sim.ai/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/sim/authentication/sim-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Workflow Automation
- Open Source
- MCP
- LLM
- Integration
- Knowledge Base
- Low-Code
---
