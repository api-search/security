---
api_specs:
- filename: saascity-io-mcp-api-openapi.yml
  format: yaml
  label: SaaSCity MCP API
  slug: saascity-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saascity-io/openapi/saascity-io-mcp-api-openapi.yml
- filename: saascity-io-nlweb-api-openapi.yml
  format: yaml
  label: SaaSCity Nlweb API
  slug: saascity-io-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saascity-io/openapi/saascity-io-nlweb-api-openapi.yml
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
  domain: saascity.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 08:33:29 2027 GMT
  host: saascity.io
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
name: SaaSCity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SaaSCity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SaaSCity
provider_slug: saascity-io
slug: saascity-io-domain-security
source_filename: saascity-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saascity.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:33:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: saascity.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saascity-io/security/saascity-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Directory
- Platform
- Startups
- Artificial Intelligence
---
