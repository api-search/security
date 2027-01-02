---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vanguard.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb  8 21:14:48 2027 GMT
  host: investor.vanguard.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 15:43:25 2027 GMT
  host: corporate.vanguard.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Vanguard Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Vanguard Group, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Vanguard Group
provider_slug: vanguard-group
slug: vanguard-group-domain-security
source_filename: vanguard-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: investor.vanguard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:14:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: corporate.vanguard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:43:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: vanguard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vanguard-group/security/vanguard-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Active Management
- Advisor Services
- Asset Management
- Brokerage
- ETFs
- Finance
- Financial Services
- Fixed Income
- Index Investing
- Institutional Investment
- Investment Management
- Money Management
- Mutual Funds
- Personal Advice
- Recordkeeping
- Retirement
- Wealth Management
---
