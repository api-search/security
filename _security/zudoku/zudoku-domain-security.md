---
api_specs:
- filename: zudoku-configuration-api-openapi.yml
  format: yaml
  label: Zudoku Configuration API
  slug: configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zudoku/openapi/zudoku-configuration-api-openapi.yml
- filename: zudoku-api-references-api-openapi.yml
  format: yaml
  label: Zudoku API References API
  slug: zudoku-api-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zudoku/openapi/zudoku-api-references-api-openapi.yml
- filename: zudoku-authentication-api-openapi.yml
  format: yaml
  label: Zudoku Authentication API
  slug: zudoku-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zudoku/openapi/zudoku-authentication-api-openapi.yml
- filename: zudoku-navigation-api-openapi.yml
  format: yaml
  label: Zudoku Navigation API
  slug: zudoku-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zudoku/openapi/zudoku-navigation-api-openapi.yml
- filename: zudoku-plugins-api-openapi.yml
  format: yaml
  label: Zudoku Plugins API
  slug: zudoku-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zudoku/openapi/zudoku-plugins-api-openapi.yml
- filename: zudoku-theming-api-openapi.yml
  format: yaml
  label: Zudoku Theming API
  slug: zudoku-theming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zudoku/openapi/zudoku-theming-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zudoku.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 13:39:16 2027 GMT
  host: www.zudoku.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 03:28:39 2027 GMT
  host: zudoku.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zudoku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zudoku, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Zudoku
provider_slug: zudoku
slug: zudoku-domain-security
source_filename: zudoku-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zudoku.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:39:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: zudoku.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:28:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zudoku.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zudoku/security/zudoku-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Developer Tools
- Documentation
---
