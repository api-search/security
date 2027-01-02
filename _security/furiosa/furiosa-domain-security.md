---
api_specs:
- filename: furiosa-health-api-openapi.yml
  format: yaml
  label: FuriosaAI Health API
  slug: furiosa-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furiosa/openapi/furiosa-health-api-openapi.yml
- filename: furiosa-models-api-openapi.yml
  format: yaml
  label: FuriosaAI Models API
  slug: furiosa-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furiosa/openapi/furiosa-models-api-openapi.yml
- filename: furiosa-predict-api-api-openapi.yml
  format: yaml
  label: FuriosaAI Predict API
  slug: furiosa-predict-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furiosa/openapi/furiosa-predict-api-api-openapi.yml
- filename: furiosa-repository-api-openapi.yml
  format: yaml
  label: FuriosaAI Repository API
  slug: furiosa-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furiosa/openapi/furiosa-repository-api-openapi.yml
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
  domain: furiosa.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 02:35:14 2027 GMT
  host: furiosa.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:59:18 2027 GMT
  host: developer.furiosa.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FuriosaAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FuriosaAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: FuriosaAI
provider_slug: furiosa
slug: furiosa-domain-security
source_filename: furiosa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: furiosa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 02:35:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.furiosa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:59:18 2027 GMT\n  hsts: false\ndomains:\n- domain: furiosa.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/furiosa/security/furiosa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Machine Learning
- Inference
- Semiconductors
- NPU
- Hardware
- LLM
- Model Serving
- Kubernetes
- Developer Tools
- Compute
- Infrastructure
---
