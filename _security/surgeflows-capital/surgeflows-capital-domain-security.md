---
api_specs:
- filename: surgeflows-capital-companies-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Companies API
  slug: surgeflows-capital-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-companies-api-openapi.yml
- filename: surgeflows-capital-meta-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Meta API
  slug: surgeflows-capital-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-meta-api-openapi.yml
- filename: surgeflows-capital-signature-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Signature API
  slug: surgeflows-capital-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-signature-api-openapi.yml
- filename: surgeflows-capital-snapshots-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Snapshots API
  slug: surgeflows-capital-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-snapshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: surgeflows.capital
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 10:23:51 2027 GMT
  host: surgeflows.capital
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: SurgeFlow Public Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SurgeFlow Public Data API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SurgeFlow Public Data API
provider_slug: surgeflows-capital
slug: surgeflows-capital-domain-security
source_filename: surgeflows-capital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surgeflows.capital\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:23:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: surgeflows.capital\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surgeflows-capital/security/surgeflows-capital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Stock Research
- Market Data
- Institutional Ownership
- Macro Indicators
- Factor Models
---
