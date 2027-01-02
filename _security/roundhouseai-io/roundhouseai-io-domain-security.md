---
api_specs:
- filename: roundhouseai-io-account-api-openapi.yml
  format: yaml
  label: Roundhouse Account API
  slug: roundhouseai-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-account-api-openapi.yml
- filename: roundhouseai-io-capabilities-api-openapi.yml
  format: yaml
  label: Roundhouse Capabilities API
  slug: roundhouseai-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-capabilities-api-openapi.yml
- filename: roundhouseai-io-discovery-api-openapi.yml
  format: yaml
  label: Roundhouse Discovery API
  slug: roundhouseai-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-discovery-api-openapi.yml
- filename: roundhouseai-io-entities-api-openapi.yml
  format: yaml
  label: Roundhouse Entities API
  slug: roundhouseai-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-entities-api-openapi.yml
- filename: roundhouseai-io-kya-api-openapi.yml
  format: yaml
  label: Roundhouse KYA API
  slug: roundhouseai-io-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-kya-api-openapi.yml
- filename: roundhouseai-io-mcp-api-openapi.yml
  format: yaml
  label: Roundhouse MCP API
  slug: roundhouseai-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-mcp-api-openapi.yml
- filename: roundhouseai-io-settlements-api-openapi.yml
  format: yaml
  label: Roundhouse Settlements API
  slug: roundhouseai-io-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-settlements-api-openapi.yml
- filename: roundhouseai-io-sql-api-openapi.yml
  format: yaml
  label: Roundhouse SQL API
  slug: roundhouseai-io-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-sql-api-openapi.yml
- filename: roundhouseai-io-telemetry-api-openapi.yml
  format: yaml
  label: Roundhouse Telemetry API
  slug: roundhouseai-io-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-telemetry-api-openapi.yml
- filename: roundhouseai-io-x402-api-openapi.yml
  format: yaml
  label: Roundhouse X402 API
  slug: roundhouseai-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundhouseai-io/openapi/roundhouseai-io-x402-api-openapi.yml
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
  domain: roundhouseai.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 18:08:00 2027 GMT
  host: roundhouseai.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 17:30:22 2027 GMT
  host: api.roundhouseai.io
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
name: Roundhouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roundhouse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Roundhouse
provider_slug: roundhouseai-io
slug: roundhouseai-io-domain-security
source_filename: roundhouseai-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roundhouseai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:08:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.roundhouseai.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:30:22 2027 GMT\n  hsts: false\ndomains:\n- domain: roundhouseai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roundhouseai-io/security/roundhouseai-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agentic Payments
- On-chain Identity
- TrustLayer
- Analytics
---
