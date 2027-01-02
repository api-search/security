---
api_specs:
- filename: negativeev-com-a2a-api-openapi.yml
  format: yaml
  label: NegativeEV A2a API
  slug: negativeev-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-a2a-api-openapi.yml
- filename: negativeev-com-keys-api-openapi.yml
  format: yaml
  label: NegativeEV Keys API
  slug: negativeev-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-keys-api-openapi.yml
- filename: negativeev-com-mcp-api-openapi.yml
  format: yaml
  label: NegativeEV MCP API
  slug: negativeev-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-mcp-api-openapi.yml
- filename: negativeev-com-slate-api-openapi.yml
  format: yaml
  label: NegativeEV Slate API
  slug: negativeev-com-slate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-slate-api-openapi.yml
- filename: negativeev-com-usage-api-openapi.yml
  format: yaml
  label: NegativeEV Usage API
  slug: negativeev-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeev-com/openapi/negativeev-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: negativeev.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: negativeev.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 21:54:38 2027 GMT
  host: negativeev.com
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
name: NegativeEV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NegativeEV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: NegativeEV
provider_slug: negativeev-com
slug: negativeev-com-domain-security
source_filename: negativeev-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: negativeev.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:54:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: negativeev.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: negativeev.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/negativeev-com/security/negativeev-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Sports Betting
- simulation analysis
- parlay calculator
- AI Agents
---
