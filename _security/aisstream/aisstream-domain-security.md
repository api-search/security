---
api_specs:
- filename: aisstream-asyncapi.yml
  format: yaml
  label: AISStream AIS Stream API
  slug: aisstream-ais-stream-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aisstream/asyncapi/aisstream-asyncapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: aisstream.io
  spf: true
hosts:
- cert_expires: Feb 19 07:47:13 2027 GMT
  host: aisstream.io
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 21:30:25 2027 GMT
  host: stream.aisstream.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AISStream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AISStream, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AISStream
provider_slug: aisstream
slug: aisstream-domain-security
source_filename: aisstream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aisstream.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:47:13 2027 GMT\n  hsts: null\n- host: stream.aisstream.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:30:25 2027 GMT\n  hsts: null\ndomains:\n- domain: aisstream.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aisstream/security/aisstream-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vessel Tracking
- AIS
- Maritime
- Ship Tracking
- Real-Time Data
- WebSocket
- Streaming
- Ships
- Maritime Data
- Location
- Real-Time
---
