---
api_specs:
- filename: ticketsdata-openapi-generated.yml
  format: yaml
  label: TicketsData API
  slug: ticketsdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketsdata/openapi/_ae-authored/ticketsdata-openapi-generated.yml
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
  domain: ticketsdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 27 16:59:00 2027 GMT
  host: ticketsdata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-space.ticketsdata.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TicketsData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TicketsData, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TicketsData
provider_slug: ticketsdata
slug: ticketsdata-domain-security
source_filename: ticketsdata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ticketsdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:59:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-space.ticketsdata.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ticketsdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticketsdata/security/ticketsdata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ticketing
- Real-Time Data
- Market Intelligence
---
