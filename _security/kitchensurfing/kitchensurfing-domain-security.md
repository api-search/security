---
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
  domain: kitchensurfing.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 08:44:48 2027 GMT
  host: www.kitchensurfing.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kitchensurfing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kitchensurfing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Kitchensurfing
provider_slug: kitchensurfing
slug: kitchensurfing-domain-security
source_filename: kitchensurfing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kitchensurfing.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  5 08:44:48 2027 GMT\n  hsts: false\ndomains:\n- domain: kitchensurfing.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kitchensurfing/security/kitchensurfing-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Company
- Defunct
- Food and Beverage
- Marketplace
- On-Demand
- Hospitality
- Local Services
- Consumer
---
