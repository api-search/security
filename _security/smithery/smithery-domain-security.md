---
api_specs:
- filename: smithery-connect-api-openapi.yml
  format: yaml
  label: Smithery Connect API
  slug: smithery-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-connect-api-openapi.yml
- filename: smithery-connect-mcp-api-openapi.yml
  format: yaml
  label: Smithery connect.mcp API
  slug: smithery-connect-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-connect-mcp-api-openapi.yml
- filename: smithery-domains-api-openapi.yml
  format: yaml
  label: Smithery Domains API
  slug: smithery-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-domains-api-openapi.yml
- filename: smithery-health-api-openapi.yml
  format: yaml
  label: Smithery Health API
  slug: smithery-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-health-api-openapi.yml
- filename: smithery-namespaces-api-openapi.yml
  format: yaml
  label: Smithery Namespaces API
  slug: smithery-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-namespaces-api-openapi.yml
- filename: smithery-organizations-api-openapi.yml
  format: yaml
  label: Smithery Organizations API
  slug: smithery-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-organizations-api-openapi.yml
- filename: smithery-servers-api-openapi.yml
  format: yaml
  label: Smithery Servers API
  slug: smithery-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-servers-api-openapi.yml
- filename: smithery-skills-api-openapi.yml
  format: yaml
  label: Smithery Skills API
  slug: smithery-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-skills-api-openapi.yml
- filename: smithery-tokens-api-openapi.yml
  format: yaml
  label: Smithery Tokens API
  slug: smithery-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithery/openapi/smithery-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smithery.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 13:29:37 2027 GMT
  host: smithery.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.smithery.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Smithery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smithery, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smithery
provider_slug: smithery
slug: smithery-domain-security
source_filename: smithery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smithery.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:29:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.smithery.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: smithery.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smithery/security/smithery-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- MCP
- AI Agents
- Developer Tools
- Registry
- Skills
- Tool Discovery
---
