---
api_specs:
- filename: seavantage-openapi-generated.yml
  format: yaml
  label: SeaVantage API
  slug: seavantage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seavantage/openapi/_ae-authored/seavantage-openapi-generated.yml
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
  domain: seavantage.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 26 00:33:08 2027 GMT
  host: www.seavantage.com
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
- cert_expires: Jan 19 13:01:57 2027 GMT
  host: developer.seavantage.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 23 00:05:21 2027 GMT
  host: svmp.seavantage.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SeaVantage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeaVantage, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SeaVantage
provider_slug: seavantage
slug: seavantage-domain-security
source_filename: seavantage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.seavantage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 00:33:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.seavantage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:01:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: svmp.seavantage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 00:05:21 2027 GMT\n  hsts: false\ndomains:\n- domain: seavantage.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seavantage/security/seavantage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ocean Freight Visibility
- Cargo Tracking
- Port Congestion
- Ship AIS
- Predictive ETA
- Maritime Data
- API Integration
- Supply Chain
---
