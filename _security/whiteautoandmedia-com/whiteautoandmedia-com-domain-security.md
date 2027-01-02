---
api_specs:
- filename: whiteautoandmedia-com-openapi-generated.yml
  format: yaml
  label: White Automotive & Media Services API
  slug: whiteautoandmedia-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whiteautoandmedia-com/openapi/_ae-authored/whiteautoandmedia-com-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: whiteautoandmedia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Mar  5 04:24:04 2027 GMT
  host: whiteautoandmedia.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Mar  5 04:24:04 2027 GMT
  host: www.whiteautoandmedia.com
  hsts: true
  hsts_max_age: 2592000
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
name: White Automotive & Media Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for White Automotive & Media Services, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: White Automotive & Media Services
provider_slug: whiteautoandmedia-com
slug: whiteautoandmedia-com-domain-security
source_filename: whiteautoandmedia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whiteautoandmedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:24:04 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.whiteautoandmedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:24:04 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: whiteautoandmedia.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/whiteautoandmedia-com/security/whiteautoandmedia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Automotive Electronics
- GM Parts
- Vehicle Upgrades
- Fleet Services
- Repair Shop Supplies
---
