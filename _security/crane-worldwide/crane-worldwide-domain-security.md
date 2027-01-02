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
  domain: craneww.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: May  7 12:28:16 2027 GMT
  host: www.craneww.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 10 09:18:04 2027 GMT
  host: api-portal.craneww.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Crane Worldwide Logistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crane Worldwide Logistics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Crane Worldwide Logistics
provider_slug: crane-worldwide
slug: crane-worldwide-domain-security
source_filename: crane-worldwide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.craneww.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 12:28:16 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api-portal.craneww.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 09:18:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: craneww.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crane-worldwide/security/crane-worldwide-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- 3PL
- Air Freight
- Customs Brokerage
- Distribution
- Freight
- Logistics
- Ocean Freight
- Supply Chain
- Trucking
- Warehousing
- Fortune 1000
---
