---
api_specs:
- filename: nwsppr-ai-agents-api-openapi.yml
  format: yaml
  label: nwsppr Agents API
  slug: nwsppr-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-agents-api-openapi.yml
- filename: nwsppr-ai-nwsppr-api-for-ai-agents-api-openapi.yml
  format: yaml
  label: nwsppr Nwsppr API For AI Agents API
  slug: nwsppr-ai-nwsppr-api-for-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-nwsppr-api-for-ai-agents-api-openapi.yml
- filename: nwsppr-ai-pricing-json-api-openapi.yml
  format: yaml
  label: nwsppr Pricing.json API
  slug: nwsppr-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-pricing-json-api-openapi.yml
- filename: nwsppr-ai-stories-api-openapi.yml
  format: yaml
  label: nwsppr Stories API
  slug: nwsppr-ai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-stories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nwsppr.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 19:32:23 2027 GMT
  host: nwsppr.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: nwsppr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nwsppr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: nwsppr
provider_slug: nwsppr-ai
slug: nwsppr-ai-domain-security
source_filename: nwsppr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nwsppr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:32:23 2027 GMT\n  hsts: false\ndomains:\n- domain: nwsppr.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nwsppr-ai/security/nwsppr-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- News
- Media Monitoring
- Competitive Intelligence
- Marketing
- MCP
- x402
- AI Agents
---
