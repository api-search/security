---
api_specs:
- filename: beatseek-io-analysis-api-openapi.yml
  format: yaml
  label: BeatSeek Analysis API
  slug: beatseek-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatseek-io/openapi/beatseek-io-analysis-api-openapi.yml
- filename: beatseek-io-discovery-api-openapi.yml
  format: yaml
  label: BeatSeek Discovery API
  slug: beatseek-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatseek-io/openapi/beatseek-io-discovery-api-openapi.yml
- filename: beatseek-io-playlists-api-openapi.yml
  format: yaml
  label: BeatSeek Playlists API
  slug: beatseek-io-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatseek-io/openapi/beatseek-io-playlists-api-openapi.yml
- filename: beatseek-io-resolution-api-openapi.yml
  format: yaml
  label: BeatSeek Resolution API
  slug: beatseek-io-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatseek-io/openapi/beatseek-io-resolution-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beatseek.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 03:19:07 2027 GMT
  host: beatseek.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BeatSeek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BeatSeek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BeatSeek
provider_slug: beatseek-io
slug: beatseek-io-domain-security
source_filename: beatseek-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beatseek.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 03:19:07 2027 GMT\n  hsts: false\ndomains:\n- domain: beatseek.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beatseek-io/security/beatseek-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Music
- SoundCloud
- DJ
- Audio Analysis
- MCP
- Search
---
