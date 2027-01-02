---
api_specs:
- filename: vidplate-app-account-api-openapi.yml
  format: yaml
  label: VidPlate Account API
  slug: vidplate-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-account-api-openapi.yml
- filename: vidplate-app-render-nodes-api-openapi.yml
  format: yaml
  label: VidPlate Render nodes API
  slug: vidplate-app-render-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-render-nodes-api-openapi.yml
- filename: vidplate-app-render-presets-api-openapi.yml
  format: yaml
  label: VidPlate Render presets API
  slug: vidplate-app-render-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-render-presets-api-openapi.yml
- filename: vidplate-app-renders-api-openapi.yml
  format: yaml
  label: VidPlate Renders API
  slug: vidplate-app-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-renders-api-openapi.yml
- filename: vidplate-app-storage-destinations-api-openapi.yml
  format: yaml
  label: VidPlate Storage destinations API
  slug: vidplate-app-storage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-storage-destinations-api-openapi.yml
- filename: vidplate-app-templates-api-openapi.yml
  format: yaml
  label: VidPlate Templates API
  slug: vidplate-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-templates-api-openapi.yml
- filename: vidplate-app-uploads-api-openapi.yml
  format: yaml
  label: VidPlate Uploads API
  slug: vidplate-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-uploads-api-openapi.yml
- filename: vidplate-app-webhook-endpoints-api-openapi.yml
  format: yaml
  label: VidPlate Webhook endpoints API
  slug: vidplate-app-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-webhook-endpoints-api-openapi.yml
- filename: vidplate-app-media-jobs-api-openapi.yml
  format: yaml
  label: VidPlate Media jobs API
  slug: vidplate-app-media-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-media-jobs-api-openapi.yml
- filename: vidplate-app-print-api-openapi.yml
  format: yaml
  label: VidPlate Print API
  slug: vidplate-app-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-print-api-openapi.yml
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
  domain: vidplate.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 17:26:43 2027 GMT
  host: vidplate.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 17:26:43 2027 GMT
  host: api.vidplate.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VidPlate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VidPlate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VidPlate
provider_slug: vidplate-app
slug: vidplate-app-domain-security
source_filename: vidplate-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidplate.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:26:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vidplate.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:26:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vidplate.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidplate-app/security/vidplate-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Video
- Rendering
- 3D
- Templates
---
