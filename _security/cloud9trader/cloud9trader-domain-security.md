---
api_specs:
- filename: cloud9trader-cloud9trader-api-api-openapi.yml
  format: yaml
  label: Cloud9trader Cloud9trader API
  slug: cloud9trader-cloud9trader-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud9trader/openapi/cloud9trader-cloud9trader-api-api-openapi.yml
- filename: cloud9trader-currency-api-openapi.yml
  format: yaml
  label: Cloud9trader Currency API
  slug: cloud9trader-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud9trader/openapi/cloud9trader-currency-api-openapi.yml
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
  domain: cloud9trader.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 12:00:12 2027 GMT
  host: www.cloud9trader.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.cloud9trader.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloud9trader Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloud9trader, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Cloud9trader
provider_slug: cloud9trader
slug: cloud9trader-domain-security
source_filename: cloud9trader-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloud9trader.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:00:12 2027 GMT\n  hsts: false\n- host: api.cloud9trader.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cloud9trader.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloud9trader/security/cloud9trader-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Fintech
- Cryptocurrency
- Trading
---
