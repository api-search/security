---
api_specs:
- filename: akri-metrics-api-openapi.yml
  format: yaml
  label: Akri Metrics API
  slug: akri-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akri/openapi/akri-metrics-api-openapi.yml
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
  domain: akri.sh
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: akri.sh
  https: false
  https_record:
    present: false
- cert_expires: Feb 27 17:10:47 2027 GMT
  host: docs.akri.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Akri Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akri, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Akri
provider_slug: akri
slug: akri-domain-security
source_filename: akri-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: akri.sh\n  https_record:\n    present: false\n  https: false\n- host: docs.akri.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:10:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: akri.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/akri/security/akri-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Device Management
- Edge Computing
- IoT
- Kubernetes
- CNCF
- Open Source
- OPC UA
- ONVIF
- udev
---
