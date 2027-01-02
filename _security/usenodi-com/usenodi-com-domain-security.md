---
api_specs:
- filename: usenodi-com-a2a-api-openapi.yml
  format: yaml
  label: Nodi AI A2a API
  slug: usenodi-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenodi-com/openapi/usenodi-com-a2a-api-openapi.yml
- filename: usenodi-com-mcp-api-openapi.yml
  format: yaml
  label: Nodi AI MCP API
  slug: usenodi-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenodi-com/openapi/usenodi-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h3
      - h2
      target: www.usenodi.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: usenodi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Jan 21 20:34:58 2027 GMT
  host: www.usenodi.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nodi AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nodi AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nodi AI
provider_slug: usenodi-com
slug: usenodi-com-domain-security
source_filename: usenodi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usenodi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usenodi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.usenodi.com\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/usenodi-com/security/usenodi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Automation
- Chatbots
---
