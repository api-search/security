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
  domain: bellwethercoffee.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 12:56:36 2027 GMT
  host: bellwethercoffee.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bellwether Coffee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bellwether Coffee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bellwether Coffee
provider_slug: bellwether-coffee
slug: bellwether-coffee-domain-security
source_filename: bellwether-coffee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bellwethercoffee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bellwethercoffee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bellwether-coffee/security/bellwether-coffee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Coffee
- Coffee Roasting
- Food and Beverage
- Hardware
- Manufacturing
- Climate Tech
- Sustainability
- Marketplace
- Retail
---
