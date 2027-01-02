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
  domain: ally.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.ally.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: devapi.invest.ally.com
  https: false
  https_record:
    present: false
- host: api.ally.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ally Financial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ally Financial, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ally Financial
provider_slug: ally-financial
slug: ally-financial-domain-security
source_filename: ally-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ally.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: devapi.invest.ally.com\n  https_record:\n    present: false\n  https: false\n- host: api.ally.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ally.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ally-financial/security/ally-financial-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Auto Finance
- Investing
- Lending
- Open Finance
- United States
- Super-Regional Bank
- Fortune 500
- Consumer Banking
- Brokerage
- Trading
- Finance
- Stocks
- Options
- Market Data
- Self-Directed
- Financial Services
---
