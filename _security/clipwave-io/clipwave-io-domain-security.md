---
api_specs:
- filename: clipwave-io-account-api-openapi.yml
  format: yaml
  label: ManyMotions Account API
  slug: clipwave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-account-api-openapi.yml
- filename: clipwave-io-gpt-api-openapi.yml
  format: yaml
  label: ManyMotions Gpt API
  slug: clipwave-io-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-gpt-api-openapi.yml
- filename: clipwave-io-image-api-openapi.yml
  format: yaml
  label: ManyMotions Image API
  slug: clipwave-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-image-api-openapi.yml
- filename: clipwave-io-jobs-api-openapi.yml
  format: yaml
  label: ManyMotions Jobs API
  slug: clipwave-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-jobs-api-openapi.yml
- filename: clipwave-io-media-studio-api-openapi.yml
  format: yaml
  label: ManyMotions Media Studio API
  slug: clipwave-io-media-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-media-studio-api-openapi.yml
- filename: clipwave-io-models-api-openapi.yml
  format: yaml
  label: ManyMotions Models API
  slug: clipwave-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-models-api-openapi.yml
- filename: clipwave-io-video-api-openapi.yml
  format: yaml
  label: ManyMotions Video API
  slug: clipwave-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-video-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: clipwave.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 07:10:26 2027 GMT
  host: clipwave.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ManyMotions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ManyMotions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ManyMotions
provider_slug: clipwave-io
slug: clipwave-io-domain-security
source_filename: clipwave-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clipwave.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:10:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clipwave.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clipwave-io/security/clipwave-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Video Editing
- Generative Media
- MCP
- Marketing
---
