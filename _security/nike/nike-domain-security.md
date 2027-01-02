---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nike.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - facebook
  - github
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: nike.com
  hsts: true
  hsts_max_age: 2628000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.nike.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 23 08:36:49 2027 GMT
  host: api.nike.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nike Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nike, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nike
provider_slug: nike
slug: nike-domain-security
source_filename: nike-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nike.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2628000\n- host: developer.nike.com\n  https_record:\n    present: false\n  https: false\n- host: api.nike.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:36:49 2027 GMT\n  hsts: null\ndomains:\n- domain: nike.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nike/security/nike-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Fashion
- Apparel
- Footwear
- Sportswear
- Sporting Goods
---
