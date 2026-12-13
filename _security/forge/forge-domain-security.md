---
api_specs:
- filename: forge-approvals-api-openapi.yml
  format: yaml
  label: Forge Approvals API
  slug: forge-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-approvals-api-openapi.yml
- filename: forge-audit-api-openapi.yml
  format: yaml
  label: Forge Audit API
  slug: forge-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-audit-api-openapi.yml
- filename: forge-capabilities-api-openapi.yml
  format: yaml
  label: Forge Capabilities API
  slug: forge-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-capabilities-api-openapi.yml
- filename: forge-compliance-api-openapi.yml
  format: yaml
  label: Forge Compliance API
  slug: forge-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-compliance-api-openapi.yml
- filename: forge-findings-api-openapi.yml
  format: yaml
  label: Forge Findings API
  slug: forge-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-findings-api-openapi.yml
- filename: forge-fleet-api-openapi.yml
  format: yaml
  label: Forge Fleet API
  slug: forge-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-fleet-api-openapi.yml
- filename: forge-governance-api-openapi.yml
  format: yaml
  label: Forge Governance API
  slug: forge-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-governance-api-openapi.yml
- filename: forge-inventory-api-openapi.yml
  format: yaml
  label: Forge Inventory API
  slug: forge-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-inventory-api-openapi.yml
- filename: forge-investigation-api-openapi.yml
  format: yaml
  label: Forge Investigation API
  slug: forge-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-investigation-api-openapi.yml
- filename: forge-managed-config-api-openapi.yml
  format: yaml
  label: Forge Managed Config API
  slug: forge-managed-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-managed-config-api-openapi.yml
- filename: forge-mcp-api-openapi.yml
  format: yaml
  label: Forge MCP API
  slug: forge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-mcp-api-openapi.yml
- filename: forge-mcp-registry-api-openapi.yml
  format: yaml
  label: Forge MCP Registry API
  slug: forge-mcp-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-mcp-registry-api-openapi.yml
- filename: forge-native-canary-api-openapi.yml
  format: yaml
  label: Forge Native Canary API
  slug: forge-native-canary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-native-canary-api-openapi.yml
- filename: forge-operations-api-openapi.yml
  format: yaml
  label: Forge Operations API
  slug: forge-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-operations-api-openapi.yml
- filename: forge-policies-api-openapi.yml
  format: yaml
  label: Forge Policies API
  slug: forge-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-policies-api-openapi.yml
- filename: forge-resources-api-openapi.yml
  format: yaml
  label: Forge Resources API
  slug: forge-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-resources-api-openapi.yml
- filename: forge-service-accounts-api-openapi.yml
  format: yaml
  label: Forge Service Accounts API
  slug: forge-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-service-accounts-api-openapi.yml
- filename: forge-settings-api-openapi.yml
  format: yaml
  label: Forge Settings API
  slug: forge-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-settings-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: forge.ai
  spf: true
hosts:
- cert_expires: Jan  3 02:19:31 2027 GMT
  host: www.forge.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Forge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Forge
provider_slug: forge
slug: forge-domain-security
source_filename: forge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forge.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 02:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: forge.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forge/security/forge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Governance
- Security
- Enterprise
- Agents
---
