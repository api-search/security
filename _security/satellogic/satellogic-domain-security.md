---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: satellogic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: satellogic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 20 15:48:03 2027 GMT
  host: developers.satellogic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Satellogic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Satellogic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Satellogic
provider_slug: satellogic
slug: satellogic-domain-security
source_filename: satellogic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: satellogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: developers.satellogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 15:48:03 2027 GMT\n  hsts: false\ndomains:\n- domain: satellogic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/satellogic/security/satellogic-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Earth Observation
- Satellite Imagery
- Geospatial
- Remote Sensing
- High Resolution
- Sub-Meter Imagery
- Multispectral
- Hyperspectral
- Tasking
- Archives
- Aleph
- New Sat
- Constellation
- Defense and Intelligence
- Energy and Mining
- Insurance
- Climate
---
