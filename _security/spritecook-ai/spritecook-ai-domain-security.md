---
api_specs:
- filename: spritecook-ai-account-api-openapi.yml
  format: yaml
  label: spritecook-ai Account API
  slug: spritecook-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-account-api-openapi.yml
- filename: spritecook-ai-animation-api-openapi.yml
  format: yaml
  label: spritecook-ai Animation API
  slug: spritecook-ai-animation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-animation-api-openapi.yml
- filename: spritecook-ai-assets-api-openapi.yml
  format: yaml
  label: spritecook-ai Assets API
  slug: spritecook-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-assets-api-openapi.yml
- filename: spritecook-ai-catalog-api-openapi.yml
  format: yaml
  label: spritecook-ai Catalog API
  slug: spritecook-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-catalog-api-openapi.yml
- filename: spritecook-ai-generation-api-openapi.yml
  format: yaml
  label: spritecook-ai Generation API
  slug: spritecook-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-generation-api-openapi.yml
- filename: spritecook-ai-jobs-api-openapi.yml
  format: yaml
  label: spritecook-ai Jobs API
  slug: spritecook-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-jobs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spritecook.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 13 11:15:11 2027 GMT
  host: spritecook.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 03:04:45 2027 GMT
  host: www.spritecook.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 16:49:34 2027 GMT
  host: api.spritecook.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: spritecook-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spritecook-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: spritecook-ai
provider_slug: spritecook-ai
slug: spritecook-ai-domain-security
source_filename: spritecook-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spritecook.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 11:15:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.spritecook.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:04:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spritecook.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 16:49:34 2027 GMT\n  hsts: null\ndomains:\n- domain: spritecook.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spritecook-ai/security/spritecook-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Pixel Art
- Game Development
- Software-as-a-Service
- Graphics
---
