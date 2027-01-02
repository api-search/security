---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rentamac.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  7 19:02:02 2027 GMT
  host: rentamac.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rentamac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rentamac, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rentamac
provider_slug: rentamac-io
slug: rentamac-io-domain-security
source_filename: rentamac-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rentamac.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:02:02 2027 GMT\n  hsts: false\ndomains:\n- domain: rentamac.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentamac-io/security/rentamac-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud
- Mac
- Hosting
- Development
---
