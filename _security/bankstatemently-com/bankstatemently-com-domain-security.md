---
api_specs:
- filename: openapi.json
  format: json
  label: Bankstatemently API
  slug: bankstatemently-api
  spec_type: OpenAPI
  url: https://api.bankstatemently.com/v1/openapi.json
- filename: bankstatemently-com-v1-openapi.json
  format: json
  label: Bankstatemently API V1 API
  slug: bankstatemently-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankstatemently-com/openapi/_original/bankstatemently-com-v1-openapi.json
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
  domain: bankstatemently.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Mar  3 15:47:00 2027 GMT
  host: bankstatemently.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 11:30:48 2027 GMT
  host: api.bankstatemently.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bankstatemently Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bankstatemently, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bankstatemently
provider_slug: bankstatemently-com
slug: bankstatemently-com-domain-security
source_filename: bankstatemently-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bankstatemently.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:47:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bankstatemently.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:30:48 2027 GMT\n  hsts: null\ndomains:\n- domain: bankstatemently.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bankstatemently-com/security/bankstatemently-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banking
- Data Conversion
- Software-as-a-Service
---
