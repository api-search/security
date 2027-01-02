---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ethanallen.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - facebook
  - google
hosts:
- cert_expires: Mar 18 16:10:05 2027 GMT
  host: www.ethanallen.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: developer.ethanallen.com
  https: false
  https_record:
    present: false
- host: api.ethanallen.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ethan Allen Interiors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ethan Allen Interiors, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ethan Allen Interiors
provider_slug: ethan-allen-interiors
slug: ethan-allen-interiors-domain-security
source_filename: ethan-allen-interiors-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ethanallen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 18 16:10:05 2027 GMT\n  hsts: false\n- host: developer.ethanallen.com\n  https_record:\n    present: false\n  https: false\n- host: api.ethanallen.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ethanallen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ethan-allen-interiors/security/ethan-allen-interiors-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Furniture
- Home Design
- Retail
- Home Decor
- Interior Design
- Custom Furniture
- Credit Card - Furniture - Home Design - Retail
---
