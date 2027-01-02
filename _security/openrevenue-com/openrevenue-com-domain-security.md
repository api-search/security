---
api_specs:
- filename: openrevenue-com-account-api-openapi.yml
  format: yaml
  label: OpenRevenue Account API
  slug: openrevenue-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-account-api-openapi.yml
- filename: openrevenue-com-analytics-api-openapi.yml
  format: yaml
  label: OpenRevenue Analytics API
  slug: openrevenue-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-analytics-api-openapi.yml
- filename: openrevenue-com-funnels-api-openapi.yml
  format: yaml
  label: OpenRevenue Funnels API
  slug: openrevenue-com-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-funnels-api-openapi.yml
- filename: openrevenue-com-performance-api-openapi.yml
  format: yaml
  label: OpenRevenue Performance API
  slug: openrevenue-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-performance-api-openapi.yml
- filename: openrevenue-com-visitors-api-openapi.yml
  format: yaml
  label: OpenRevenue Visitors API
  slug: openrevenue-com-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-visitors-api-openapi.yml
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
  domain: openrevenue.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 05:55:06 2027 GMT
  host: www.openrevenue.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 14:42:18 2027 GMT
  host: docs.openrevenue.com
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
- cert_expires: Feb 10 05:03:13 2027 GMT
  host: api.openrevenue.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenRevenue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenRevenue, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenRevenue
provider_slug: openrevenue-com
slug: openrevenue-com-domain-security
source_filename: openrevenue-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openrevenue.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:55:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.openrevenue.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.openrevenue.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:03:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: openrevenue.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openrevenue-com/security/openrevenue-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Web
- Privacy
- Revenue
- Marketing
- Company
---
