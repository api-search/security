---
api_specs:
- filename: mynth-io-account-api-openapi.yml
  format: yaml
  label: Mynth Account API
  slug: mynth-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-account-api-openapi.yml
- filename: mynth-io-api-keys-api-openapi.yml
  format: yaml
  label: Mynth API Keys API
  slug: mynth-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-api-keys-api-openapi.yml
- filename: mynth-io-destinations-api-openapi.yml
  format: yaml
  label: Mynth Destinations API
  slug: mynth-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-destinations-api-openapi.yml
- filename: mynth-io-image-api-openapi.yml
  format: yaml
  label: Mynth Image API
  slug: mynth-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-image-api-openapi.yml
- filename: mynth-io-models-api-openapi.yml
  format: yaml
  label: Mynth Models API
  slug: mynth-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-models-api-openapi.yml
- filename: mynth-io-system-api-openapi.yml
  format: yaml
  label: Mynth System API
  slug: mynth-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-system-api-openapi.yml
- filename: mynth-io-tasks-api-openapi.yml
  format: yaml
  label: Mynth Tasks API
  slug: mynth-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-tasks-api-openapi.yml
- filename: mynth-io-video-api-openapi.yml
  format: yaml
  label: Mynth Video API
  slug: mynth-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-video-api-openapi.yml
- filename: mynth-io-webhooks-api-openapi.yml
  format: yaml
  label: Mynth Webhooks API
  slug: mynth-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mynth.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:48:28 2027 GMT
  host: mynth.io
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
name: Mynth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mynth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Mynth
provider_slug: mynth-io
slug: mynth-io-domain-security
source_filename: mynth-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mynth.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:48:28 2027 GMT\n  hsts: false\ndomains:\n- domain: mynth.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mynth-io/security/mynth-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Generative Media
- MCP
- Webhook
---
