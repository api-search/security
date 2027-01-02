---
api_specs:
- filename: paycensus-com-openapi-generated.yml
  format: yaml
  label: PayCensus — Agent Trust Rank & Gate Tools API
  slug: paycensus-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paycensus-com/openapi/_ae-authored/paycensus-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paycensus.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 29 03:48:37 2027 GMT
  host: paycensus.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PayCensus — Agent Trust Rank & Gate Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayCensus — Agent Trust Rank & Gate Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PayCensus — Agent Trust Rank & Gate Tools
provider_slug: paycensus-com
slug: paycensus-com-domain-security
source_filename: paycensus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paycensus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 03:48:37 2027 GMT\n  hsts: false\ndomains:\n- domain: paycensus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paycensus-com/security/paycensus-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- AI
- Blockchain
- Data
---
