---
api_specs:
- filename: semidata-dev-agent-integration-api-openapi.yml
  format: yaml
  label: semidata-dev Agent Integration API
  slug: semidata-dev-agent-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semidata-dev/openapi/semidata-dev-agent-integration-api-openapi.yml
- filename: semidata-dev-supply-chain-intelligence-api-openapi.yml
  format: yaml
  label: semidata-dev Supply Chain Intelligence API
  slug: semidata-dev-supply-chain-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semidata-dev/openapi/semidata-dev-supply-chain-intelligence-api-openapi.yml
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
      - mcp
      target: semidata.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: semidata.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 14:49:04 2027 GMT
  host: semidata.dev
  hsts: null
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
name: semidata-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for semidata-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: semidata-dev
provider_slug: semidata-dev
slug: semidata-dev-domain-security
source_filename: semidata-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semidata.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:49:04 2027 GMT\n  hsts: null\ndomains:\n- domain: semidata.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: semidata.dev\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/semidata-dev/security/semidata-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Semiconductors
- Quantum
- Supply Chain
- Data API
- Intelligence
---
