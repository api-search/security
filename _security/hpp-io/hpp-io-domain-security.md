---
api_specs:
- filename: hpp-io-audit-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Audit API
  slug: hpp-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-audit-api-openapi.yml
- filename: hpp-io-images-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Images API
  slug: hpp-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-images-api-openapi.yml
- filename: hpp-io-limits-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Limits API
  slug: hpp-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-limits-api-openapi.yml
- filename: hpp-io-llm-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Llm API
  slug: hpp-io-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-llm-api-openapi.yml
- filename: hpp-io-logs-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Logs API
  slug: hpp-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-logs-api-openapi.yml
- filename: hpp-io-quota-check-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Quota Check API
  slug: hpp-io-quota-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-quota-check-api-openapi.yml
- filename: hpp-io-usage-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Usage API
  slug: hpp-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hpp.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 05:48:03 2027 GMT
  host: hpp.io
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
name: HPP (House Party Protocol) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HPP (House Party Protocol), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HPP (House Party Protocol)
provider_slug: hpp-io
slug: hpp-io-domain-security
source_filename: hpp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hpp.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:48:03 2027 GMT\n  hsts: false\ndomains:\n- domain: hpp.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hpp-io/security/hpp-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Blockchain
- Layer 2
- Payments
- x402
- MCP
- Agents
- Account Abstraction
---
