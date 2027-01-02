---
api_specs:
- filename: ieee-metadata-search-api-openapi.yml
  format: yaml
  label: IEEE Xplore Metadata Search API
  slug: ieee-metadata-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ieee/openapi/ieee-metadata-search-api-openapi.yml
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
  domain: ieee.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: ieeexplore.ieee.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 20:56:04 2027 GMT
  host: developer.ieee.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 20:56:04 2027 GMT
  host: ieeexploreapi.ieee.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IEEE Xplore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IEEE Xplore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IEEE Xplore
provider_slug: ieee
slug: ieee-domain-security
source_filename: ieee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ieeexplore.ieee.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\n- host: developer.ieee.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:56:04 2027 GMT\n  hsts: false\n- host: ieeexploreapi.ieee.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:56:04 2027 GMT\n  hsts: null\ndomains:\n- domain: ieee.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ieee/security/ieee-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Scholarly Publishing
- Engineering
- Computer Science
- Standards
- Research
- Academic
- Technology
- Publishing
- Science
---
