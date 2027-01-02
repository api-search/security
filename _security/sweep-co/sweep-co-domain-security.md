---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sweep.net
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 04:53:39 2027 GMT
  host: www.sweep.net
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
name: Sweep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sweep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Sweep
provider_slug: sweep-co
slug: sweep-co-domain-security
source_filename: sweep-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sweep.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 04:53:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sweep.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  spf: false\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sweep-co/security/sweep-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sustainability
- Carbon Management
- Carbon Accounting
- ESG
- ESG Reporting
- Climate
- Greenhouse Gas
- GHG Protocol
- Scope 3 Emissions
- Financed Emissions
- CSRD
- ISSB
- SB 253
- TCFD
- SFDR
- CDP
- Supply Chain
- Value Chain
- Compliance
- Disclosure
- Audit
---
