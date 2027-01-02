---
api_specs:
- filename: rightmoney-com-business-api-openapi.yml
  format: yaml
  label: Right Money Business API
  slug: rightmoney-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-business-api-openapi.yml
- filename: rightmoney-com-onboarding-api-openapi.yml
  format: yaml
  label: Right Money Onboarding API
  slug: rightmoney-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-onboarding-api-openapi.yml
- filename: rightmoney-com-user-api-openapi.yml
  format: yaml
  label: Right Money User API
  slug: rightmoney-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-user-api-openapi.yml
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
  domain: rightmoney.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 01:11:10 2027 GMT
  host: rightmoney.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 13:30:40 2027 GMT
  host: www.rightmoney.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 00:24:36 2027 GMT
  host: app.rightmoney.com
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
name: Right Money Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Right Money, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Right Money
provider_slug: rightmoney-com
slug: rightmoney-com-domain-security
source_filename: rightmoney-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rightmoney.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:11:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.rightmoney.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:30:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.rightmoney.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:24:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rightmoney.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rightmoney-com/security/rightmoney-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Artificial Intelligence
- Budgeting
- Banking
- Personal Finance
---
