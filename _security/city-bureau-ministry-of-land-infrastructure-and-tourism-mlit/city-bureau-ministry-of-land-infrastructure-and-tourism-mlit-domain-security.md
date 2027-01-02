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
  dnssec_validated: true
  domain: go.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 14:59:59 2027 GMT
  host: www.mlit.go.jp
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: City Bureau, Ministry of Land, Infrastructure and Tourism (MLIT) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for City Bureau, Ministry of Land, Infrastructure and Tourism (MLIT), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: City Bureau, Ministry of Land, Infrastructure and Tourism (MLIT)
provider_slug: city-bureau-ministry-of-land-infrastructure-and-tourism-mlit
slug: city-bureau-ministry-of-land-infrastructure-and-tourism-mlit-domain-security
source_filename: city-bureau-ministry-of-land-infrastructure-and-tourism-mlit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mlit.go.jp\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 14:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: go.jp\n  dnssec: false\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/city-bureau-ministry-of-land-infrastructure-and-tourism-mlit/security/city-bureau-ministry-of-land-infrastructure-and-tourism-mlit-domain-security.yml
summary_line: TLSv1.3
tags:
- Government
- Geospatial
- Open Data
- Urban Planning
- Japan
---
