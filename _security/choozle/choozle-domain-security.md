---
api_specs:
- filename: choozle-authorization-api-openapi.yml
  format: yaml
  label: Choozle Authorization API
  slug: choozle-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choozle/openapi/choozle-authorization-api-openapi.yml
- filename: choozle-reporting-api-openapi.yml
  format: yaml
  label: Choozle Reporting API
  slug: choozle-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choozle/openapi/choozle-reporting-api-openapi.yml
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
  domain: choozle.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb  2 11:33:50 2027 GMT
  host: choozle.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 11:33:50 2027 GMT
  host: app.choozle.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Choozle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Choozle, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Choozle
provider_slug: choozle
slug: choozle-domain-security
source_filename: choozle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: choozle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:33:50 2027 GMT\n  hsts: null\n- host: app.choozle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:33:50 2027 GMT\n  hsts: false\ndomains:\n- domain: choozle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/choozle/security/choozle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Digital Advertising
- Programmatic Advertising
- DSP
- Advertising Reporting
- Campaign Reporting
- Display Advertising
- Connected TV
- CTV
- Video Advertising
- Native Advertising
- Digital Out Of Home
- Reporting
- Real-Time Bidding
- RTB
- AdTech
---
