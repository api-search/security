---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peregrinehydrogen.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 14:43:47 2027 GMT
  host: peregrinehydrogen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Peregrine Hydrogen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peregrine Hydrogen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Peregrine Hydrogen
provider_slug: peregrine-hydrogen
slug: peregrine-hydrogen-domain-security
source_filename: peregrine-hydrogen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peregrinehydrogen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 14:43:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peregrinehydrogen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peregrine-hydrogen/security/peregrine-hydrogen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hydrogen
- Clean Energy
- Climate Tech
- Chemicals
- Decarbonization
---
