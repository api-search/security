---
api_specs:
- filename: fastpix-data-api-openapi.yml
  format: yaml
  label: FastPix Data API
  slug: fastpix-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-data-api-openapi.yml
- filename: fastpix-drm-api-openapi.yml
  format: yaml
  label: FastPix DRM API
  slug: fastpix-drm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-drm-api-openapi.yml
- filename: fastpix-in-video-ai-api-openapi.yml
  format: yaml
  label: FastPix In-Video AI API
  slug: fastpix-in-video-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-in-video-ai-api-openapi.yml
- filename: fastpix-live-streaming-api-openapi.yml
  format: yaml
  label: FastPix Live Streaming API
  slug: fastpix-live-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-live-streaming-api-openapi.yml
- filename: fastpix-on-demand-api-openapi.yml
  format: yaml
  label: FastPix On-Demand API
  slug: fastpix-on-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-on-demand-api-openapi.yml
- filename: fastpix-playback-api-openapi.yml
  format: yaml
  label: FastPix Playback API
  slug: fastpix-playback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-playback-api-openapi.yml
- filename: fastpix-signing-keys-api-openapi.yml
  format: yaml
  label: FastPix Signing Keys API
  slug: fastpix-signing-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-signing-keys-api-openapi.yml
- filename: fastpix-simulcast-api-openapi.yml
  format: yaml
  label: FastPix Simulcast API
  slug: fastpix-simulcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastpix/openapi/fastpix-simulcast-api-openapi.yml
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
  domain: fastpix.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 23:04:33 2027 GMT
  host: www.fastpix.io
  hsts: false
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
- cert_expires: Feb 13 01:14:48 2027 GMT
  host: docs.fastpix.io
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
- cert_expires: Feb 18 23:04:33 2027 GMT
  host: api.fastpix.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FastPix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastPix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FastPix
provider_slug: fastpix
slug: fastpix-domain-security
source_filename: fastpix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fastpix.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:04:33 2027 GMT\n  hsts: false\n- host: docs.fastpix.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:14:48 2027 GMT\n  hsts: null\n- host: api.fastpix.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:04:33 2027 GMT\n  hsts: null\ndomains:\n- domain: fastpix.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastpix/security/fastpix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video
- Streaming
- Live Streaming
- Video-on-Demand
- Encoding
- Playback
- Video Analytics
---
