---
api_specs:
- filename: calculate-co-nz-calculators-api-openapi.yml
  format: yaml
  label: Calculate.co.nz Calculators API
  slug: calculate-co-nz-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculate-co-nz/openapi/calculate-co-nz-calculators-api-openapi.yml
- filename: calculate-co-nz-discovery-api-openapi.yml
  format: yaml
  label: Calculate.co.nz Discovery API
  slug: calculate-co-nz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculate-co-nz/openapi/calculate-co-nz-discovery-api-openapi.yml
- filename: calculate-co-nz-reference-data-api-openapi.yml
  format: yaml
  label: Calculate.co.nz Reference data API
  slug: calculate-co-nz-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculate-co-nz/openapi/calculate-co-nz-reference-data-api-openapi.yml
- filename: calculate-co-nz-service-api-openapi.yml
  format: yaml
  label: Calculate.co.nz Service API
  slug: calculate-co-nz-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calculate-co-nz/openapi/calculate-co-nz-service-api-openapi.yml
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
  domain: calculate.co.nz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 00:22:02 2027 GMT
  host: calculate.co.nz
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
- cert_expires: Mar 13 00:22:02 2027 GMT
  host: www.calculate.co.nz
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
- cert_expires: Mar  9 05:47:18 2027 GMT
  host: api.calculate.co.nz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Calculate.co.nz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Calculate.co.nz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Calculate.co.nz
provider_slug: calculate-co-nz
slug: calculate-co-nz-domain-security
source_filename: calculate-co-nz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: calculate.co.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:22:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.calculate.co.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:22:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.calculate.co.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:47:18 2027 GMT\n  hsts: null\ndomains:\n- domain: calculate.co.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calculate-co-nz/security/calculate-co-nz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Calculators
- New Zealand
- Free
- Education
---
