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
  domain: exchange-data.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 18:05:14 2027 GMT
  host: www.exchange-data.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 15:10:44 2027 GMT
  host: developer.exchange-data.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 15:10:44 2027 GMT
  host: api3.exchange-data.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Exchange Data International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exchange Data International, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Exchange Data International
provider_slug: exchange-data-international
slug: exchange-data-international-domain-security
source_filename: exchange-data-international-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exchange-data.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:05:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.exchange-data.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 15:10:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api3.exchange-data.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 15:10:44 2027 GMT\n  hsts: null\ndomains:\n- domain: exchange-data.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exchange-data-international/security/exchange-data-international-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Market Data
- Corporate Actions
- Reference Data
- End of Day Pricing
- Fixed Income
- Derivatives
- Economic Data
- Stocks
---
