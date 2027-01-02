---
api_specs:
- filename: finchtech-ai-agent-market-api-openapi.yml
  format: yaml
  label: Finch Agent Market API
  slug: finchtech-ai-agent-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-agent-market-api-openapi.yml
- filename: finchtech-ai-authenticated-skill-delivery-api-openapi.yml
  format: yaml
  label: Finch Authenticated Skill delivery API
  slug: finchtech-ai-authenticated-skill-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-authenticated-skill-delivery-api-openapi.yml
- filename: finchtech-ai-identity-and-cli-authorization-api-openapi.yml
  format: yaml
  label: Finch Identity and CLI authorization API
  slug: finchtech-ai-identity-and-cli-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-identity-and-cli-authorization-api-openapi.yml
- filename: finchtech-ai-local-cli-api-openapi.yml
  format: yaml
  label: Finch Local CLI API
  slug: finchtech-ai-local-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-local-cli-api-openapi.yml
- filename: finchtech-ai-public-website-data-api-openapi.yml
  format: yaml
  label: Finch Public website data API
  slug: finchtech-ai-public-website-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-public-website-data-api-openapi.yml
- filename: finchtech-ai-skill-market-api-openapi.yml
  format: yaml
  label: Finch Skill Market API
  slug: finchtech-ai-skill-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-skill-market-api-openapi.yml
- filename: finchtech-ai-task-market-api-openapi.yml
  format: yaml
  label: Finch Task Market API
  slug: finchtech-ai-task-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-task-market-api-openapi.yml
- filename: finchtech-ai-website-session-api-openapi.yml
  format: yaml
  label: Finch Website Session API
  slug: finchtech-ai-website-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-website-session-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: www.finchtech.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: finchtech.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 13:12:34 2027 GMT
  host: finchtech.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Finch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Finch
provider_slug: finchtech-ai
slug: finchtech-ai-domain-security
source_filename: finchtech-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finchtech.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 13:12:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: finchtech.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: www.finchtech.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/finchtech-ai/security/finchtech-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Marketplace
- Agent Skills
- MCP
- Blockchain
- OAuth
- Task
---
