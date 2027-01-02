---
api_specs:
- filename: praisecharts-catalog-api-openapi.yml
  format: yaml
  label: PraiseCharts Catalog API
  slug: praisecharts-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-catalog-api-openapi.yml
- filename: praisecharts-download-api-openapi.yml
  format: yaml
  label: PraiseCharts Download API
  slug: praisecharts-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-download-api-openapi.yml
- filename: praisecharts-library-api-openapi.yml
  format: yaml
  label: PraiseCharts Library API
  slug: praisecharts-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-library-api-openapi.yml
- filename: praisecharts-oauth-api-openapi.yml
  format: yaml
  label: PraiseCharts OAuth API
  slug: praisecharts-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-oauth-api-openapi.yml
- filename: praisecharts-user-api-openapi.yml
  format: yaml
  label: PraiseCharts User API
  slug: praisecharts-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-user-api-openapi.yml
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
  domain: praisecharts.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: www.praisecharts.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 13:23:46 2027 GMT
  host: developer.praisecharts.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PraiseCharts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PraiseCharts, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PraiseCharts
provider_slug: praisecharts
slug: praisecharts-domain-security
source_filename: praisecharts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.praisecharts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: false\n- host: developer.praisecharts.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:23:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: praisecharts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/praisecharts/security/praisecharts-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Christian
- Worship
- Sheet Music
- E-Commerce
---
