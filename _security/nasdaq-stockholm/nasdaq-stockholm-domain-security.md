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
  domain: nasdaqomxnordic.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - adobe
  - globalsign
  - google
hosts:
- cert_expires: May  1 23:59:59 2027 GMT
  host: nasdaqomxnordic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nasdaq Stockholm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nasdaq Stockholm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Nasdaq Stockholm
provider_slug: nasdaq-stockholm
slug: nasdaq-stockholm-domain-security
source_filename: nasdaq-stockholm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nasdaqomxnordic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nasdaqomxnordic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - adobe\n  - globalsign\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nasdaq-stockholm/security/nasdaq-stockholm-domain-security.yml
summary_line: TLSv1.3
tags:
- Market Data
- Listings
- Exchange
- Fixed Income
- ETFs
- Derivatives
- Commodities
- Sustainability
---
