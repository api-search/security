---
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
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sim.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 27 07:09:40 2027 GMT
  host: sim.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sim
provider_slug: sim
slug: sim-domain-security
source_filename: sim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sim.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:09:40 2027 GMT\n  hsts: false\ndomains:\n- domain: sim.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sim/security/sim-domain-security.yml
summary_line: TLSv1.3 · DMARC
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
