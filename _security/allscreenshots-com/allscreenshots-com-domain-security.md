---
api_specs:
- filename: allscreenshots-com-screenshots-api-openapi.yml
  format: yaml
  label: allscreenshots-com Screenshots API
  slug: allscreenshots-com-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allscreenshots-com/openapi/allscreenshots-com-screenshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: allscreenshots.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: allscreenshots.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 13:07:49 2027 GMT
  host: allscreenshots.com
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
- cert_expires: Jan 27 12:25:53 2027 GMT
  host: docs.allscreenshots.com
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
- cert_expires: Mar  6 14:35:27 2027 GMT
  host: api.allscreenshots.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: allscreenshots-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for allscreenshots-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: allscreenshots-com
provider_slug: allscreenshots-com
slug: allscreenshots-com-domain-security
source_filename: allscreenshots-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: allscreenshots.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:07:49 2027 GMT\n  hsts: false\n- host: docs.allscreenshots.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:25:53 2027 GMT\n  hsts: false\n- host: api.allscreenshots.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:35:27 2027 GMT\n  hsts: null\ndomains:\n- domain: allscreenshots.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: allscreenshots.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/allscreenshots-com/security/allscreenshots-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Screenshots
- Automation
- Marketing
- Developers
---
