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
  domain: easyar.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Jun 14 07:01:15 2027 GMT
  host: www.easyar.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: uac.easyar.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: EasyAR CRS API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EasyAR CRS API, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: EasyAR CRS API
provider_slug: easyar-crs-api
slug: easyar-crs-api-domain-security
source_filename: easyar-crs-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.easyar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 07:01:15 2027 GMT\n  hsts: false\n- host: uac.easyar.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: easyar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easyar-crs-api/security/easyar-crs-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Augmented Reality
- AR Sdk
- Cloud Recognition
- Image Recognition
- Spatial Computing
- Visual Positioning
- Computer Vision
- Developer Tools
---
