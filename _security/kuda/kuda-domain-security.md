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
  domain: kuda.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - globalsign
  - google
  - notion
hosts:
- cert_expires: Feb 23 19:34:57 2027 GMT
  host: kuda.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kuda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kuda, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kuda
provider_slug: kuda
slug: kuda-domain-security
source_filename: kuda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kuda.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 19:34:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kuda.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - globalsign\n  - google\n  - notion\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kuda/security/kuda-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Banking
- Neobank
- Digital Bank
- Consumer Banking
- Business Banking
- Open Banking
- Payments
- Transfers
- Virtual Accounts
- Disbursements
- Bill Payments
- Savings
- Cards
- Point-of-Sale
- Lending
- Fintech
- Nigeria
- Africa
- CBN Licensed
- Microfinance Bank
---
