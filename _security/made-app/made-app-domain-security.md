---
api_specs:
- filename: made-app-account-api-openapi.yml
  format: yaml
  label: Made Account API
  slug: made-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-account-api-openapi.yml
- filename: made-app-batches-api-openapi.yml
  format: yaml
  label: Made Batches API
  slug: made-app-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-batches-api-openapi.yml
- filename: made-app-editing-api-openapi.yml
  format: yaml
  label: Made Editing API
  slug: made-app-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-editing-api-openapi.yml
- filename: made-app-generations-api-openapi.yml
  format: yaml
  label: Made Generations API
  slug: made-app-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-generations-api-openapi.yml
- filename: made-app-media-api-openapi.yml
  format: yaml
  label: Made Media API
  slug: made-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-media-api-openapi.yml
- filename: made-app-meta-api-openapi.yml
  format: yaml
  label: Made Meta API
  slug: made-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-meta-api-openapi.yml
- filename: made-app-models-api-openapi.yml
  format: yaml
  label: Made Models API
  slug: made-app-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-models-api-openapi.yml
- filename: made-app-openai-compatible-api-openapi.yml
  format: yaml
  label: Made Open AI Compatible API
  slug: made-app-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-openai-compatible-api-openapi.yml
- filename: made-app-tools-api-openapi.yml
  format: yaml
  label: Made Tools API
  slug: made-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/made-app/openapi/made-app-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: made.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 06:57:12 2027 GMT
  host: made.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 06:53:38 2027 GMT
  host: www.made.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Made Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Made, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Made
provider_slug: made-app
slug: made-app-domain-security
source_filename: made-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: made.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 06:57:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.made.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:53:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: made.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/made-app/security/made-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Creative Tools
- Platform
---
