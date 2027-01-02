---
api_specs:
- filename: pruna-ai-content-delivery-api-openapi.yml
  format: yaml
  label: Pruna AI Content Delivery API
  slug: pruna-ai-content-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pruna-ai/openapi/pruna-ai-content-delivery-api-openapi.yml
- filename: pruna-ai-file-management-api-openapi.yml
  format: yaml
  label: Pruna AI File Management API
  slug: pruna-ai-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pruna-ai/openapi/pruna-ai-file-management-api-openapi.yml
- filename: pruna-ai-predictions-api-openapi.yml
  format: yaml
  label: Pruna AI Predictions API
  slug: pruna-ai-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pruna-ai/openapi/pruna-ai-predictions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pruna.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - stripe
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: www.pruna.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: docs.api.pruna.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.pruna.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pruna AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pruna AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pruna AI
provider_slug: pruna-ai
slug: pruna-ai-domain-security
source_filename: pruna-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pruna.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.api.pruna.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: false\n- host: api.pruna.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pruna.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pruna-ai/security/pruna-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Image Generation
- Video Generation
- Generative AI
- Model Optimization
- Inference
- Developer Tools
---
