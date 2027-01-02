---
api_specs:
- filename: revelator-account-api-openapi.yml
  format: yaml
  label: Revelator Account API
  slug: revelator-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-account-api-openapi.yml
- filename: revelator-accounting-api-openapi.yml
  format: yaml
  label: Revelator Accounting API
  slug: revelator-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-accounting-api-openapi.yml
- filename: revelator-analytics-api-openapi.yml
  format: yaml
  label: Revelator Analytics API
  slug: revelator-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-analytics-api-openapi.yml
- filename: revelator-distribution-api-openapi.yml
  format: yaml
  label: Revelator Distribution API
  slug: revelator-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-distribution-api-openapi.yml
- filename: revelator-integrations-api-openapi.yml
  format: yaml
  label: Revelator Integrations API
  slug: revelator-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-integrations-api-openapi.yml
- filename: revelator-lookup-api-openapi.yml
  format: yaml
  label: Revelator Lookup API
  slug: revelator-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-lookup-api-openapi.yml
- filename: revelator-revenue-api-openapi.yml
  format: yaml
  label: Revelator Revenue API
  slug: revelator-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-revenue-api-openapi.yml
- filename: revelator-royalty-tokens-api-openapi.yml
  format: yaml
  label: Revelator Royalty Tokens API
  slug: revelator-royalty-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revelator/openapi/revelator-royalty-tokens-api-openapi.yml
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
  domain: revelator.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 22:34:21 2027 GMT
  host: www.revelator.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 03:27:42 2027 GMT
  host: api-docs.revelator.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb  3 19:19:45 2027 GMT
  host: api.revelator.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Revelator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revelator, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Revelator
provider_slug: revelator
slug: revelator-domain-security
source_filename: revelator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.revelator.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:34:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-docs.revelator.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 03:27:42 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.revelator.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:19:45 2027 GMT\n  hsts: null\ndomains:\n- domain: revelator.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/revelator/security/revelator-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Distribution
- Rights
- Royalties
- Payments
- Analytics
---
