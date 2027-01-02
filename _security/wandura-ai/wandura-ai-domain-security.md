---
api_specs:
- filename: wandura-ai-jobs-api-openapi.yml
  format: yaml
  label: Wandura AI Jobs API
  slug: wandura-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wandura-ai/openapi/wandura-ai-jobs-api-openapi.yml
- filename: wandura-ai-models-api-openapi.yml
  format: yaml
  label: Wandura AI Models API
  slug: wandura-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wandura-ai/openapi/wandura-ai-models-api-openapi.yml
- filename: wandura-ai-styles-api-openapi.yml
  format: yaml
  label: Wandura AI Styles API
  slug: wandura-ai-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wandura-ai/openapi/wandura-ai-styles-api-openapi.yml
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
  domain: wandura.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 14:04:01 2027 GMT
  host: wandura.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 19:54:49 2027 GMT
  host: www.wandura.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 14:17:25 2027 GMT
  host: api.wandura.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wandura AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wandura AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wandura AI
provider_slug: wandura-ai
slug: wandura-ai-domain-security
source_filename: wandura-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wandura.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:04:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.wandura.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:54:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wandura.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 14:17:25 2027 GMT\n  hsts: null\ndomains:\n- domain: wandura.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wandura-ai/security/wandura-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Creative
- Media
- Studio
- Generative
---
