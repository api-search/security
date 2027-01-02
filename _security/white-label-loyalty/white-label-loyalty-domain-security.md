---
api_specs:
- filename: white-label-loyalty-openapi.yml
  format: yaml
  label: White Label Loyalty Rewards API
  slug: white-label-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/white-label-loyalty/openapi/white-label-loyalty-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whitelabel-loyalty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 24 17:54:52 2027 GMT
  host: whitelabel-loyalty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: White Label Loyalty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for White Label Loyalty, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: White Label Loyalty
provider_slug: white-label-loyalty
slug: white-label-loyalty-domain-security
source_filename: white-label-loyalty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whitelabel-loyalty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:54:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whitelabel-loyalty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/white-label-loyalty/security/white-label-loyalty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Loyalty
- Enterprise
- Platform
---
