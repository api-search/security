---
api_specs:
- filename: api
  format: yaml
  label: Protomaps Hosted Tile API
  slug: protomaps-hosted-tile-api
  spec_type: OpenAPI
  url: https://protomaps.com/api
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
  domain: protomaps.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 19:58:24 2027 GMT
  host: protomaps.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 10:42:54 2027 GMT
  host: api.protomaps.com
  hsts: null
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
- cert_expires: Jan 29 15:09:44 2027 GMT
  host: docs.protomaps.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Protomaps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Protomaps, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Protomaps
provider_slug: protomaps
slug: protomaps-domain-security
source_filename: protomaps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: protomaps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:58:24 2027 GMT\n  hsts: false\n- host: api.protomaps.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:42:54 2027 GMT\n  hsts: null\n- host: docs.protomaps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 15:09:44 2027 GMT\n  hsts: false\ndomains:\n- domain: protomaps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/protomaps/security/protomaps-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Maps
- Tiles
- Geospatial
- PMTiles
- Vector Tiles
- Open Source
- Self-Hosted
- OpenStreetMap
---
