---
api_specs:
- filename: tooltrace-io-analysis-api-openapi.yml
  format: yaml
  label: ToolTrace Analysis API
  slug: tooltrace-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-analysis-api-openapi.yml
- filename: tooltrace-io-extraction-api-openapi.yml
  format: yaml
  label: ToolTrace Extraction API
  slug: tooltrace-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-extraction-api-openapi.yml
- filename: tooltrace-io-verification-api-openapi.yml
  format: yaml
  label: ToolTrace Verification API
  slug: tooltrace-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-verification-api-openapi.yml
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
  domain: tooltrace.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 06:35:26 2027 GMT
  host: tooltrace.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  8 06:35:26 2027 GMT
  host: api.tooltrace.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ToolTrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolTrace, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: ToolTrace
provider_slug: tooltrace-io
slug: tooltrace-io-domain-security
source_filename: tooltrace-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tooltrace.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:35:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tooltrace.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:35:26 2027 GMT\n  hsts: null\ndomains:\n- domain: tooltrace.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tooltrace-io/security/tooltrace-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- Web Scraping
- SEO
- Data Enrichment
- API Platform
- Company
---
