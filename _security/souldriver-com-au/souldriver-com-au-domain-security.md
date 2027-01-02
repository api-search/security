---
api_specs:
- filename: souldriver-com-au-ask-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Ask API
  slug: souldriver-com-au-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-ask-api-openapi.yml
- filename: souldriver-com-au-check-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Check API
  slug: souldriver-com-au-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-check-api-openapi.yml
- filename: souldriver-com-au-coverage-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Coverage API
  slug: souldriver-com-au-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-coverage-api-openapi.yml
- filename: souldriver-com-au-grant-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Grant API
  slug: souldriver-com-au-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-grant-api-openapi.yml
- filename: souldriver-com-au-health-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Health API
  slug: souldriver-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: souldriver.com.au
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 17:12:25 2027 GMT
  host: souldriver.com.au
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KARP Research by SoulDriver Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KARP Research by SoulDriver, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: KARP Research by SoulDriver
provider_slug: souldriver-com-au
slug: souldriver-com-au-domain-security
source_filename: souldriver-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: souldriver.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:12:25 2027 GMT\n  hsts: false\ndomains:\n- domain: souldriver.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/souldriver-com-au/security/souldriver-com-au-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Research
- Fact Checking
- Artificial Intelligence
- Multi-Model
- MCP
- A2A
- x402
- Agent-Native
---
