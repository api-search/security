---
api_specs:
- filename: danseici-fr-events-api-openapi.yml
  format: yaml
  label: Danse Ici Events API
  slug: danseici-fr-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danseici-fr/openapi/danseici-fr-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: danseici.fr
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 21:46:56 2027 GMT
  host: danseici.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 07:17:25 2027 GMT
  host: www.danseici.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Danse Ici Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Danse Ici, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Danse Ici
provider_slug: danseici-fr
slug: danseici-fr-domain-security
source_filename: danseici-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: danseici.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 21:46:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.danseici.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:17:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: danseici.fr\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/danseici-fr/security/danseici-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Dance
- Event
- Paris
- Community
- Platform
---
