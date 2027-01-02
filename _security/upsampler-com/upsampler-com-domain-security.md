---
api_specs:
- filename: upsampler-com-files-api-openapi.yml
  format: yaml
  label: Upsampler Files API
  slug: upsampler-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-files-api-openapi.yml
- filename: upsampler-com-image-upscale-api-openapi.yml
  format: yaml
  label: Upsampler Image upscale API
  slug: upsampler-com-image-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-image-upscale-api-openapi.yml
- filename: upsampler-com-jobs-api-openapi.yml
  format: yaml
  label: Upsampler Jobs API
  slug: upsampler-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-jobs-api-openapi.yml
- filename: upsampler-com-utilities-api-openapi.yml
  format: yaml
  label: Upsampler Utilities API
  slug: upsampler-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-utilities-api-openapi.yml
- filename: upsampler-com-video-upscale-api-openapi.yml
  format: yaml
  label: Upsampler Video upscale API
  slug: upsampler-com-video-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-video-upscale-api-openapi.yml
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
  domain: upsampler.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 14:32:23 2027 GMT
  host: upsampler.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Upsampler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upsampler, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Upsampler
provider_slug: upsampler-com
slug: upsampler-com-domain-security
source_filename: upsampler-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upsampler.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:32:23 2027 GMT\n  hsts: false\ndomains:\n- domain: upsampler.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upsampler-com/security/upsampler-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Image Generation
- AI Video Generation
- Image Upscaling
- Video Upscaling
- Creators
- Pay-as-you-go
---
