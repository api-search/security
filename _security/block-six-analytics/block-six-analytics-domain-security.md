---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blocksixanalytics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 05:08:42 2027 GMT
  host: www.blocksixanalytics.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Block Six Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Block Six Analytics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Block Six Analytics
provider_slug: block-six-analytics
slug: block-six-analytics-domain-security
source_filename: block-six-analytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blocksixanalytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: blocksixanalytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/block-six-analytics/security/block-six-analytics-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Sponsorship Analytics
- Partnership Scoreboard
- Valuation Analysis
- Audience Analysis
- Media Analysis
- Social Analysis
- Influencer Analysis
---
