---
api_specs:
- filename: prodia-embedding-information-api-openapi.yml
  format: yaml
  label: Prodia Embedding Information API
  slug: prodia-embedding-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-embedding-information-api-openapi.yml
- filename: prodia-image-upscaling-api-openapi.yml
  format: yaml
  label: Prodia Image Upscaling API
  slug: prodia-image-upscaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-image-upscaling-api-openapi.yml
- filename: prodia-job-information-api-openapi.yml
  format: yaml
  label: Prodia Job Information API
  slug: prodia-job-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-job-information-api-openapi.yml
- filename: prodia-lora-information-api-openapi.yml
  format: yaml
  label: Prodia Lora Information API
  slug: prodia-lora-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-lora-information-api-openapi.yml
- filename: prodia-model-checkpoint-information-api-openapi.yml
  format: yaml
  label: Prodia Model/Checkpoint Information API
  slug: prodia-model-checkpoint-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-model-checkpoint-information-api-openapi.yml
- filename: prodia-sampler-information-api-openapi.yml
  format: yaml
  label: Prodia Sampler Information API
  slug: prodia-sampler-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sampler-information-api-openapi.yml
- filename: prodia-sd-1-x-image-generation-api-openapi.yml
  format: yaml
  label: Prodia SD 1.X Image Generation API
  slug: prodia-sd-1-x-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sd-1-x-image-generation-api-openapi.yml
- filename: prodia-sdxl-image-generation-api-openapi.yml
  format: yaml
  label: Prodia SDXL Image Generation API
  slug: prodia-sdxl-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sdxl-image-generation-api-openapi.yml
- filename: prodia-utilities-api-openapi.yml
  format: yaml
  label: Prodia Utilities API
  slug: prodia-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prodia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 11:09:01 2027 GMT
  host: prodia.com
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
name: Prodia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prodia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Prodia
provider_slug: prodia
slug: prodia-domain-security
source_filename: prodia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prodia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:09:01 2027 GMT\n  hsts: false\ndomains:\n- domain: prodia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prodia/security/prodia-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Platform
---
