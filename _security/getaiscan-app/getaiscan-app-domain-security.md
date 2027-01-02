---
api_specs:
- filename: getaiscan-app-agent-api-openapi.yml
  format: yaml
  label: AIScan Agent API
  slug: getaiscan-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaiscan-app/openapi/getaiscan-app-agent-api-openapi.yml
- filename: getaiscan-app-ai-visibility-api-openapi.yml
  format: yaml
  label: AIScan AI Visibility API
  slug: getaiscan-app-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaiscan-app/openapi/getaiscan-app-ai-visibility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getaiscan.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 21:04:07 2027 GMT
  host: getaiscan.app
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 21:02:01 2027 GMT
  host: api.getaiscan.app
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AIScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIScan, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AIScan
provider_slug: getaiscan-app
slug: getaiscan-app-domain-security
source_filename: getaiscan-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getaiscan.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:04:07 2027 GMT\n  hsts: false\n- host: api.getaiscan.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:02:01 2027 GMT\n  hsts: false\ndomains:\n- domain: getaiscan.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getaiscan-app/security/getaiscan-app-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Visibility
- Website Auditing
- SEO
- Answer Engine Optimization
- Generative Engine Optimization
- Agents
- Agentic Commerce
- A2A
- MCP
- x402
- Agent-Native
---
