---
api_specs:
- filename: varg-ai-account-api-openapi.yml
  format: yaml
  label: varg.ai Account API
  slug: varg-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-account-api-openapi.yml
- filename: varg-ai-analytics-api-openapi.yml
  format: yaml
  label: varg.ai Analytics API
  slug: varg-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-analytics-api-openapi.yml
- filename: varg-ai-billing-api-openapi.yml
  format: yaml
  label: varg.ai Billing API
  slug: varg-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-billing-api-openapi.yml
- filename: varg-ai-files-api-openapi.yml
  format: yaml
  label: varg.ai Files API
  slug: varg-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-files-api-openapi.yml
- filename: varg-ai-folders-api-openapi.yml
  format: yaml
  label: varg.ai Folders API
  slug: varg-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-folders-api-openapi.yml
- filename: varg-ai-generation-api-openapi.yml
  format: yaml
  label: varg.ai Generation API
  slug: varg-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-generation-api-openapi.yml
- filename: varg-ai-jobs-api-openapi.yml
  format: yaml
  label: varg.ai Jobs API
  slug: varg-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-jobs-api-openapi.yml
- filename: varg-ai-lineage-api-openapi.yml
  format: yaml
  label: varg.ai Lineage API
  slug: varg-ai-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-lineage-api-openapi.yml
- filename: varg-ai-presets-api-openapi.yml
  format: yaml
  label: varg.ai Presets API
  slug: varg-ai-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-presets-api-openapi.yml
- filename: varg-ai-pricing-api-openapi.yml
  format: yaml
  label: varg.ai Pricing API
  slug: varg-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-pricing-api-openapi.yml
- filename: varg-ai-skills-api-openapi.yml
  format: yaml
  label: varg.ai Skills API
  slug: varg-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-skills-api-openapi.yml
- filename: varg-ai-templates-api-openapi.yml
  format: yaml
  label: varg.ai Templates API
  slug: varg-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-templates-api-openapi.yml
- filename: varg-ai-tools-api-openapi.yml
  format: yaml
  label: varg.ai Tools API
  slug: varg-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varg-ai/openapi/varg-ai-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: varg.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: varg.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 14:01:37 2027 GMT
  host: varg.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  7 14:01:37 2027 GMT
  host: docs.varg.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 12 11:39:09 2027 GMT
  host: api.varg.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: varg.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for varg.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: varg.ai
provider_slug: varg-ai
slug: varg-ai-domain-security
source_filename: varg-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: varg.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:01:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.varg.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:01:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.varg.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:39:09 2027 GMT\n  hsts: false\ndomains:\n- domain: varg.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: varg.ai\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/varg-ai/security/varg-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Video
- Platform
- Collaboration
---
