---
api_specs:
- filename: webrevenuescan-com-account-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Account API
  slug: webrevenuescan-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-account-api-openapi.yml
- filename: webrevenuescan-com-jobs-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Jobs API
  slug: webrevenuescan-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-jobs-api-openapi.yml
- filename: webrevenuescan-com-meta-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Meta API
  slug: webrevenuescan-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-meta-api-openapi.yml
- filename: webrevenuescan-com-scans-api-openapi.yml
  format: yaml
  label: WebRevenue Scan Scans API
  slug: webrevenuescan-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webrevenuescan-com/openapi/webrevenuescan-com-scans-api-openapi.yml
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
  domain: webrevenuescan.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:54:58 2027 GMT
  host: webrevenuescan.com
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
- cert_expires: Mar 12 06:57:25 2027 GMT
  host: api.webrevenuescan.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WebRevenue Scan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebRevenue Scan, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WebRevenue Scan
provider_slug: webrevenuescan-com
slug: webrevenuescan-com-domain-security
source_filename: webrevenuescan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webrevenuescan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:54:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.webrevenuescan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 06:57:25 2027 GMT\n  hsts: false\ndomains:\n- domain: webrevenuescan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webrevenuescan-com/security/webrevenuescan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Revenue
- SEO
- Marketing
- Local Business
- Website Audit
---
