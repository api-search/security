---
api_specs:
- filename: kia-api-api-openapi.yml
  format: yaml
  label: Kia 계정 API
  slug: kia-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kia/openapi/kia-api-api-openapi.yml
- filename: kia-default-api-openapi.yml
  format: yaml
  label: Kia 개인정보 제공 동의 및 철회 API
  slug: kia-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kia/openapi/kia-default-api-openapi.yml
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
  domain: kia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: www.kia.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.kia.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: prd.kr-ccapi.kia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kia, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kia
provider_slug: kia
slug: kia-domain-security
source_filename: kia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: false\n- host: developer.kia.com\n  https_record:\n    present: false\n  https: false\n- host: prd.kr-ccapi.kia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kia/security/kia-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Connected Vehicles
- Vehicle Data
- OAuth
- Company
- Authentication
---
