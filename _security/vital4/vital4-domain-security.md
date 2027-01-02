---
api_specs:
- filename: vital4-openapi-generated.yml
  format: yaml
  label: Vital4 API
  slug: vital4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vital4/openapi/_ae-authored/vital4-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vital4.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 29 00:19:34 2027 GMT
  host: vital4.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vital4 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vital4, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vital4
provider_slug: vital4
slug: vital4-domain-security
source_filename: vital4-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vital4.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:19:34 2027 GMT\n  hsts: false\ndomains:\n- domain: vital4.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vital4/security/vital4-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AML
- KYC
- Sanctions Screening
- Compliance
- Watchlist
- Politically Exposed Persons
- Adverse Media
- RegTech
---
