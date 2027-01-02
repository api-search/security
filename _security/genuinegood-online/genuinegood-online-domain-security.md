---
api_specs:
- filename: genuinegood-online-api-pass-api-openapi.yml
  format: yaml
  label: Genuine Good News API pass API
  slug: genuinegood-online-api-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-api-pass-api-openapi.yml
- filename: genuinegood-online-grant-brief-api-openapi.yml
  format: yaml
  label: Genuine Good News grant brief API
  slug: genuinegood-online-grant-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-brief-api-openapi.yml
- filename: genuinegood-online-grant-detail-api-openapi.yml
  format: yaml
  label: Genuine Good News grant detail API
  slug: genuinegood-online-grant-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-detail-api-openapi.yml
- filename: genuinegood-online-grant-matching-api-openapi.yml
  format: yaml
  label: Genuine Good News grant matching API
  slug: genuinegood-online-grant-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-matching-api-openapi.yml
- filename: genuinegood-online-grant-preflight-api-openapi.yml
  format: yaml
  label: Genuine Good News grant preflight API
  slug: genuinegood-online-grant-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-preflight-api-openapi.yml
- filename: genuinegood-online-grants-api-openapi.yml
  format: yaml
  label: Genuine Good News Grants API
  slug: genuinegood-online-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: genuinegood.online
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 18:18:51 2027 GMT
  host: genuinegood.online
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Genuine Good News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genuine Good News, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Genuine Good News
provider_slug: genuinegood-online
slug: genuinegood-online-domain-security
source_filename: genuinegood-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genuinegood.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:18:51 2027 GMT\n  hsts: false\ndomains:\n- domain: genuinegood.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genuinegood-online/security/genuinegood-online-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Newsletters
- Grants API
- News
- Community
- Non-Profit
---
