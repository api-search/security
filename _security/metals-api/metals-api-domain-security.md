---
api_specs:
- filename: metals-api-analytics-api-openapi.yml
  format: yaml
  label: Metals-API Analytics API
  slug: metals-api-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-api/openapi/metals-api-analytics-api-openapi.yml
- filename: metals-api-conversion-api-openapi.yml
  format: yaml
  label: Metals-API Conversion API
  slug: metals-api-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-api/openapi/metals-api-conversion-api-openapi.yml
- filename: metals-api-rates-api-openapi.yml
  format: yaml
  label: Metals-API Rates API
  slug: metals-api-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-api/openapi/metals-api-rates-api-openapi.yml
- filename: metals-api-reference-api-openapi.yml
  format: yaml
  label: Metals-API Reference API
  slug: metals-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-api/openapi/metals-api-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: metals-api.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 12 21:15:47 2027 GMT
  host: www.metals-api.com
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
- cert_expires: Mar  7 17:17:43 2027 GMT
  host: metals-api.com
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
name: Metals-API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metals-API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Metals-API
provider_slug: metals-api
slug: metals-api-domain-security
source_filename: metals-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metals-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:15:47 2027 GMT\n  hsts: false\n- host: metals-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:17:43 2027 GMT\n  hsts: false\ndomains:\n- domain: metals-api.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metals-api/security/metals-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Currency
- Financial Data
- Gold
- Precious Metals
- Silver
---
