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
  domain: clockworksanalytics.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 10:15:01 2027 GMT
  host: clockworksanalytics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:07:32 2027 GMT
  host: portal.clockworksanalytics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Clockworks Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clockworks Analytics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clockworks Analytics
provider_slug: kgsbuildings
slug: kgsbuildings-domain-security
source_filename: kgsbuildings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clockworksanalytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:15:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.clockworksanalytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:07:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clockworksanalytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kgsbuildings/security/kgsbuildings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fault Detection
- Building Analytics
- Energy Management
- Facility Management
- AI Diagnostics
---
