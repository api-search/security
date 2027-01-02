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
  domain: 3barbiologics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 18 14:05:01 2027 GMT
  host: www.3barbiologics.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 3Bar Biologics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3Bar Biologics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 3Bar Biologics
provider_slug: 3bar-biologics
slug: 3bar-biologics-domain-security
source_filename: 3bar-biologics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.3barbiologics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:05:01 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: 3barbiologics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3bar-biologics/security/3bar-biologics-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Agriculture
- AgTech
- Biotechnology
- Agricultural Biologicals
- Biomanufacturing
- CDMO
- Microbials
- Crop Inputs
- Sustainability
- Contract Manufacturing
---
