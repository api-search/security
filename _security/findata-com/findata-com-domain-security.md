---
api_specs:
- filename: findata-com-companies-api-openapi.yml
  format: yaml
  label: FinData Companies API
  slug: findata-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findata-com/openapi/findata-com-companies-api-openapi.yml
- filename: findata-com-corporate-actions-api-openapi.yml
  format: yaml
  label: FinData Corporate actions API
  slug: findata-com-corporate-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findata-com/openapi/findata-com-corporate-actions-api-openapi.yml
- filename: findata-com-fundamentals-api-openapi.yml
  format: yaml
  label: FinData Fundamentals API
  slug: findata-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findata-com/openapi/findata-com-fundamentals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: findata.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 03:38:38 2027 GMT
  host: findata.com
  hsts: false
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
- cert_expires: Feb 11 03:14:32 2027 GMT
  host: api.findata.com
  hsts: false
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
- cert_expires: Feb 11 03:32:03 2027 GMT
  host: mcp.findata.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FinData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinData, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: FinData
provider_slug: findata-com
slug: findata-com-domain-security
source_filename: findata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: findata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:38:38 2027 GMT\n  hsts: false\n- host: api.findata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:14:32 2027 GMT\n  hsts: false\n- host: mcp.findata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:32:03 2027 GMT\n  hsts: null\ndomains:\n- domain: findata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findata-com/security/findata-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial Data
- SEC Fundamentals
- Market Data
- Research
- SEC Filings
- MCP
---
