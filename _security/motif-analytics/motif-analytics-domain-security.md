---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue ";"
  - 0 iodef "mailto:caa-alerts@airbnb.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: motifanalytics.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: motifanalytics.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Motif Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Motif Analytics, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Motif Analytics
provider_slug: motif-analytics
slug: motif-analytics-domain-security
source_filename: motif-analytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: motifanalytics.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: motifanalytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \";\"\n  - 0 iodef \"mailto:caa-alerts@airbnb.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/motif-analytics/security/motif-analytics-domain-security.yml
summary_line: DMARC
tags:
- Company
- Data Analytics
- Product Analytics
- Sequence Analytics
- Growth
- WebAssembly
- Analytics
---
