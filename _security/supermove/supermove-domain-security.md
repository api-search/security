---
api_specs:
- filename: supermove-supermove-developer-api-new-lead-endpoint-api-openapi.yml
  format: yaml
  label: Supermove Developer API New Lead Endpoint API
  slug: supermove-supermove-developer-api-new-lead-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermove/openapi/supermove-supermove-developer-api-new-lead-endpoint-api-openapi.yml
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
  domain: supermove.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 13:18:54 2027 GMT
  host: supermove.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:41:34 2027 GMT
  host: help.supermove.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Supermove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supermove, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Supermove
provider_slug: supermove
slug: supermove-domain-security
source_filename: supermove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supermove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:18:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.supermove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:41:34 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: supermove.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supermove/security/supermove-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Moving
- Moving Company Software
- Logistics
- Field Service Management
- Lead Management
- Dispatch
- Webhook
---
