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
  dnssec_validated: false
  domain: sylvera.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 16:32:54 2027 GMT
  host: www.sylvera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sylvera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sylvera, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Sylvera
provider_slug: sylvera
slug: sylvera-domain-security
source_filename: sylvera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sylvera.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:32:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sylvera.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sylvera/security/sylvera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Carbon Markets
- Voluntary Carbon Market
- Carbon Credits
- Carbon Credit Ratings
- Climate Intelligence
- Climate Tech
- ESG
- Sustainability
- MRV
- Geospatial
- Remote Sensing
- Biomass
- REDD Plus
- Nature-Based Solutions
- Carbon Removals
- CORSIA
- Article 6
- LCFS
- FuelEU Maritime
- Commodities
- Ratings Agency
- Decarbonization
- Net Zero
- Climate
---
