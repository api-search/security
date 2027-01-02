---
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
  domain: popupmagazine.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Feb 13 06:43:48 2027 GMT
  host: popupmagazine.com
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
name: Pop-Up Magazine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pop-Up Magazine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pop-Up Magazine
provider_slug: popupmagazine
slug: popupmagazine-domain-security
source_filename: popupmagazine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: popupmagazine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:43:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: popupmagazine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/popupmagazine/security/popupmagazine-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Media
- Live Events
- Storytelling
- Publishing
- Entertainment
- Brand Studio
---
