---
api_specs:
- filename: dailyhunt-catalog-api-openapi.yml
  format: yaml
  label: Dailyhunt Catalog API
  slug: dailyhunt-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-catalog-api-openapi.yml
- filename: dailyhunt-channels-api-openapi.yml
  format: yaml
  label: Dailyhunt Channels API
  slug: dailyhunt-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-channels-api-openapi.yml
- filename: dailyhunt-content-fetch-api-openapi.yml
  format: yaml
  label: Dailyhunt Content Fetch API
  slug: dailyhunt-content-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-content-fetch-api-openapi.yml
- filename: dailyhunt-cricket-api-openapi.yml
  format: yaml
  label: Dailyhunt Cricket API
  slug: dailyhunt-cricket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-cricket-api-openapi.yml
- filename: dailyhunt-feedback-api-openapi.yml
  format: yaml
  label: Dailyhunt Feedback API
  slug: dailyhunt-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-feedback-api-openapi.yml
- filename: dailyhunt-languages-api-openapi.yml
  format: yaml
  label: Dailyhunt Languages API
  slug: dailyhunt-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-languages-api-openapi.yml
- filename: dailyhunt-products-api-openapi.yml
  format: yaml
  label: Dailyhunt Products API
  slug: dailyhunt-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-products-api-openapi.yml
- filename: dailyhunt-tracking-api-openapi.yml
  format: yaml
  label: Dailyhunt Tracking API
  slug: dailyhunt-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailyhunt/openapi/dailyhunt-tracking-api-openapi.yml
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
  domain: dailyhunt.in
  mta_sts: false
  mx: 10
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.dailyhunt.in
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 10:31:34 2027 GMT
  host: api-syndication.dailyhunt.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: feed.dailyhunt.in
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dailyhunt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dailyhunt, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dailyhunt
provider_slug: dailyhunt
slug: dailyhunt-domain-security
source_filename: dailyhunt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dailyhunt.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: false\n- host: api-syndication.dailyhunt.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:31:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: feed.dailyhunt.in\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dailyhunt.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 10\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dailyhunt/security/dailyhunt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- News
- Media
- Content Syndication
- Content
- Advertising
- Video
- Localization
- India
- Mobile
---
