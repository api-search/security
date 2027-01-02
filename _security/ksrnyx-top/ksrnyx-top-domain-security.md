---
api_specs:
- filename: ksrnyx-top-openapi-generated.yml
  format: yaml
  label: Kaiserunix API
  slug: ksrnyx-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ksrnyx-top/openapi/_ae-authored/ksrnyx-top-openapi-generated.yml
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
  domain: ksrnyx.top
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 18:24:25 2027 GMT
  host: ksrnyx.top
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
- cert_expires: Feb 24 21:38:16 2027 GMT
  host: api.ksrnyx.top
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kaiserunix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaiserunix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kaiserunix
provider_slug: ksrnyx-top
slug: ksrnyx-top-domain-security
source_filename: ksrnyx-top-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ksrnyx.top\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:24:25 2027 GMT\n  hsts: null\n- host: api.ksrnyx.top\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:38:16 2027 GMT\n  hsts: false\ndomains:\n- domain: ksrnyx.top\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ksrnyx-top/security/ksrnyx-top-domain-security.yml
summary_line: TLSv1.3
tags:
- Multimedia
- Anime
- Music
- Community
- Logging
---
