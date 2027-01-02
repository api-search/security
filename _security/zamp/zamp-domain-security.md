---
api_specs:
- filename: zamp-addresses-api-openapi.yml
  format: yaml
  label: Zamp Addresses API
  slug: zamp-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-addresses-api-openapi.yml
- filename: zamp-calculations-api-openapi.yml
  format: yaml
  label: Zamp Calculations API
  slug: zamp-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-calculations-api-openapi.yml
- filename: zamp-companies-api-openapi.yml
  format: yaml
  label: Zamp Companies API
  slug: zamp-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-companies-api-openapi.yml
- filename: zamp-filings-api-openapi.yml
  format: yaml
  label: Zamp Filings API
  slug: zamp-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-filings-api-openapi.yml
- filename: zamp-registrations-api-openapi.yml
  format: yaml
  label: Zamp Registrations API
  slug: zamp-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-registrations-api-openapi.yml
- filename: zamp-tax-codes-api-openapi.yml
  format: yaml
  label: Zamp Tax Codes API
  slug: zamp-tax-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-tax-codes-api-openapi.yml
- filename: zamp-transactions-api-openapi.yml
  format: yaml
  label: Zamp Transactions API
  slug: zamp-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zamp/openapi/zamp-transactions-api-openapi.yml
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
  domain: zamp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Jan 29 14:53:15 2027 GMT
  host: zamp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 22:52:04 2027 GMT
  host: developer.zamp.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 15 10:07:24 2027 GMT
  host: api.zamp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zamp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zamp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zamp
provider_slug: zamp
slug: zamp-domain-security
source_filename: zamp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zamp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.zamp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:52:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zamp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 10:07:24 2027 GMT\n  hsts: null\ndomains:\n- domain: zamp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zamp/security/zamp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales Tax
- Automation
- Compliance
---
