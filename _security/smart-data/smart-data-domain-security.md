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
  domain: smart-data.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 09:12:58 2027 GMT
  host: www.smart-data.com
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
name: SmartData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SmartData
provider_slug: smart-data
slug: smart-data-domain-security
source_filename: smart-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smart-data.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:12:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smart-data.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smart-data/security/smart-data-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Drone Data
- Geospatial
- Asset Inspection
- Photogrammetry
- LiDAR
- Point Cloud
- 3D Visualization
- Gaussian Splatting
- Computer Vision
- Infrastructure
- Utilities
- Mining
- Forestry
- Australia
---
