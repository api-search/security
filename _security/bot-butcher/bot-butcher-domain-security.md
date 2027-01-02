---
api_specs:
- filename: bot-butcher-classification-api-openapi.yml
  format: yaml
  label: Bot Butcher Classification API
  slug: bot-butcher-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bot-butcher/openapi/bot-butcher-classification-api-openapi.yml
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
  domain: botbutcher.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 11:37:48 2027 GMT
  host: botbutcher.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 15:05:32 2027 GMT
  host: api.botbutcher.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bot Butcher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bot Butcher, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Bot Butcher
provider_slug: bot-butcher
slug: bot-butcher-domain-security
source_filename: bot-butcher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: botbutcher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:37:48 2027 GMT\n  hsts: false\n- host: api.botbutcher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:05:32 2027 GMT\n  hsts: null\ndomains:\n- domain: botbutcher.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bot-butcher/security/bot-butcher-domain-security.yml
summary_line: TLSv1.3
tags:
- Bots
- Spam Detection
- Contact Forms
- AI Classification
- Security
---
