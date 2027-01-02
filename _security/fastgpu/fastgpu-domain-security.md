---
api_specs:
- filename: fastgpu-matching-api-openapi.yml
  format: yaml
  label: FastGPU Matching API
  slug: fastgpu-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-matching-api-openapi.yml
- filename: fastgpu-prices-api-openapi.yml
  format: yaml
  label: FastGPU Prices API
  slug: fastgpu-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-prices-api-openapi.yml
- filename: fastgpu-router-api-openapi.yml
  format: yaml
  label: FastGPU Router API
  slug: fastgpu-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-router-api-openapi.yml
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
  domain: fastgpu.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 16:19:18 2027 GMT
  host: fastgpu.co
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
name: FastGPU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastGPU, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: FastGPU
provider_slug: fastgpu
slug: fastgpu-domain-security
source_filename: fastgpu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastgpu.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:19:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fastgpu.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastgpu/security/fastgpu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GPU
- Cloud
- Pricing
- Artificial Intelligence
---
