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
  domain: cowbell.insure
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 21:01:03 2027 GMT
  host: cowbell.insure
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
name: Cowbell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cowbell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Cowbell
provider_slug: cowbell
slug: cowbell-domain-security
source_filename: cowbell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cowbell.insure\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:01:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cowbell.insure\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cowbell/security/cowbell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cyber Insurance
- Insurance
- Insurtech
- Cybersecurity
- Risk Management
- Risk Assessment
- Continuous Underwriting
- Small Business
- Cowbell Factors
- Cyber Liability
- Managed Detection and Response
- Penetration Testing
- Compliance
- Quoting
- Bindings
- Brokerage
- Agencies
---
