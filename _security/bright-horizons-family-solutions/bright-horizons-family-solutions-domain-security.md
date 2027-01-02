---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brighthorizons.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  5 20:51:30 2027 GMT
  host: www.brighthorizons.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bright Horizons Family Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bright Horizons Family Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bright Horizons Family Solutions
provider_slug: bright-horizons-family-solutions
slug: bright-horizons-family-solutions-domain-security
source_filename: bright-horizons-family-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brighthorizons.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:51:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brighthorizons.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bright-horizons-family-solutions/security/bright-horizons-family-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Childcare
- Early Childhood Education
- Employee Benefits
- Back-Up Care
- Tuition Assistance
- Education Benefits
- Workforce Education
- Family Care
- Caregiver Marketplace
- Fortune 1000
---
