---
api_specs:
- filename: bidmachine-io-authentication-api-openapi.yml
  format: yaml
  label: BidMachine Authentication API
  slug: bidmachine-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidmachine-io/openapi/bidmachine-io-authentication-api-openapi.yml
- filename: bidmachine-io-placements-api-openapi.yml
  format: yaml
  label: BidMachine Placements API
  slug: bidmachine-io-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidmachine-io/openapi/bidmachine-io-placements-api-openapi.yml
- filename: bidmachine-io-reporting-api-openapi.yml
  format: yaml
  label: BidMachine Reporting API
  slug: bidmachine-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidmachine-io/openapi/bidmachine-io-reporting-api-openapi.yml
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
  domain: bidmachine.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 11 07:47:03 2027 GMT
  host: bidmachine.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 16:03:05 2027 GMT
  host: developers.bidmachine.io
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
- cert_expires: Jun 12 14:49:40 2027 GMT
  host: api-eu.bidmachine.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BidMachine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BidMachine, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BidMachine
provider_slug: bidmachine-io
slug: bidmachine-io-domain-security
source_filename: bidmachine-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bidmachine.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:47:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.bidmachine.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:03:05 2027 GMT\n  hsts: false\n- host: api-eu.bidmachine.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 14:49:40 2027 GMT\n  hsts: null\ndomains:\n- domain: bidmachine.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bidmachine-io/security/bidmachine-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- AdTech
- Mobile Advertising
- Ad Exchange
- Ad Mediation
- In-App Bidding
- OpenRTB
- App Monetization
- Programmatic Advertising
- Mobile SDK
- Reporting
- Company
---
