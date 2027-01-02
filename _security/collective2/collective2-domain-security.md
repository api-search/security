---
api_specs:
- filename: collective2-autotrade-api-openapi.yml
  format: yaml
  label: Collective2 Autotrade API
  slug: collective2-autotrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collective2/openapi/collective2-autotrade-api-openapi.yml
- filename: collective2-general-api-openapi.yml
  format: yaml
  label: Collective2 General API
  slug: collective2-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collective2/openapi/collective2-general-api-openapi.yml
- filename: collective2-strategies-api-openapi.yml
  format: yaml
  label: Collective2 Strategies API
  slug: collective2-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collective2/openapi/collective2-strategies-api-openapi.yml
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
  domain: collective2.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - postman
hosts:
- cert_expires: Mar  4 22:17:15 2027 GMT
  host: collective2.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 22:17:15 2027 GMT
  host: trade.collective2.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 12:46:01 2027 GMT
  host: api4-general.collective2.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Collective2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Collective2, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Collective2
provider_slug: collective2
slug: collective2-domain-security
source_filename: collective2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: collective2.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:17:15 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: trade.collective2.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:17:15 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api4-general.collective2.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 22 12:46:01 2027 GMT\n  hsts: false\ndomains:\n- domain: collective2.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/collective2/security/collective2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Trading
- Marketplace
- Investment
---
