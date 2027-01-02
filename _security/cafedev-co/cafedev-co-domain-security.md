---
api_specs:
- filename: cafedev-co-companies-api-openapi.yml
  format: yaml
  label: CafeDev Companies API
  slug: cafedev-co-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cafedev-co/openapi/cafedev-co-companies-api-openapi.yml
- filename: cafedev-co-jobs-api-openapi.yml
  format: yaml
  label: CafeDev Jobs API
  slug: cafedev-co-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cafedev-co/openapi/cafedev-co-jobs-api-openapi.yml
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
  domain: cafedev.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 11:30:12 2027 GMT
  host: cafedev.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 04:44:59 2027 GMT
  host: api.cafedev.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CafeDev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CafeDev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CafeDev
provider_slug: cafedev-co
slug: cafedev-co-domain-security
source_filename: cafedev-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cafedev.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:30:12 2027 GMT\n  hsts: false\n- host: api.cafedev.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:44:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cafedev.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cafedev-co/security/cafedev-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Technology
- Job
- Latin America
- Aggregator
- Free
---
