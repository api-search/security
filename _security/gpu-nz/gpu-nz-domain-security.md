---
api_specs:
- filename: gpu-nz-account-api-openapi.yml
  format: yaml
  label: gpu.nz Account API
  slug: gpu-nz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-account-api-openapi.yml
- filename: gpu-nz-auth-api-openapi.yml
  format: yaml
  label: gpu.nz Auth API
  slug: gpu-nz-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-auth-api-openapi.yml
- filename: gpu-nz-catalog-api-openapi.yml
  format: yaml
  label: gpu.nz Catalog API
  slug: gpu-nz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-catalog-api-openapi.yml
- filename: gpu-nz-instances-api-openapi.yml
  format: yaml
  label: gpu.nz Instances API
  slug: gpu-nz-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-instances-api-openapi.yml
- filename: gpu-nz-keys-api-openapi.yml
  format: yaml
  label: gpu.nz Keys API
  slug: gpu-nz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-keys-api-openapi.yml
- filename: gpu-nz-ssh-api-openapi.yml
  format: yaml
  label: gpu.nz Ssh API
  slug: gpu-nz-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-ssh-api-openapi.yml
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
  domain: gpu.nz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan  7 14:09:59 2027 GMT
  host: gpu.nz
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
name: gpu.nz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gpu.nz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: gpu.nz
provider_slug: gpu-nz
slug: gpu-nz-domain-security
source_filename: gpu-nz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gpu.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 14:09:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gpu.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gpu-nz/security/gpu-nz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- GPU
- Rentals
- Artificial Intelligence
- Compute
---
