---
api_specs:
- filename: arakel-certificate-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Certificate API
  slug: arakel-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-certificate-api-openapi.yml
- filename: arakel-coverage-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Coverage API
  slug: arakel-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-coverage-api-openapi.yml
- filename: arakel-coverage-status-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Coverage Status API
  slug: arakel-coverage-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-coverage-status-api-openapi.yml
- filename: arakel-crypto-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Crypto API
  slug: arakel-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-crypto-api-openapi.yml
- filename: arakel-evidence-bundle-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Evidence Bundle API
  slug: arakel-evidence-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-evidence-bundle-api-openapi.yml
- filename: arakel-government-data-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Government Data API
  slug: arakel-government-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-government-data-api-openapi.yml
- filename: arakel-health-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Health API
  slug: arakel-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-health-api-openapi.yml
- filename: arakel-machine-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Machine API
  slug: arakel-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-machine-api-openapi.yml
- filename: arakel-quote-api-openapi.yml
  format: yaml
  label: ARAKEL Machine Evidence Network Quote API
  slug: arakel-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arakel/openapi/arakel-quote-api-openapi.yml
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
  domain: arakelproof.space
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 11:57:21 2027 GMT
  host: proof.arakelproof.space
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
name: ARAKEL Machine Evidence Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ARAKEL Machine Evidence Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ARAKEL Machine Evidence Network
provider_slug: arakel
slug: arakel-domain-security
source_filename: arakel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proof.arakelproof.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:57:21 2027 GMT\n  hsts: null\ndomains:\n- domain: arakelproof.space\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arakel/security/arakel-domain-security.yml
summary_line: TLSv1.3
tags:
- Machine Evidence
- Compliance
- Sanctions Screening
- OFAC
- Regulatory Monitoring
- Government Data
- FDA-recalls
- Federal Spending
- Federal Register
- Counterparty Due Diligence
- Agent-Native
- x402
- Pay-per-call
- MCP
- A2A
---
