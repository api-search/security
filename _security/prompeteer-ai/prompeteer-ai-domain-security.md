---
api_specs:
- filename: prompeteer-ai-ai-visibility-api-openapi.yml
  format: yaml
  label: Mantar Ai Visibility API
  slug: prompeteer-ai-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-ai-visibility-api-openapi.yml
- filename: prompeteer-ai-beacon-site-check-api-openapi.yml
  format: yaml
  label: Mantar Beacon Site check API
  slug: prompeteer-ai-beacon-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-beacon-site-check-api-openapi.yml
- filename: prompeteer-ai-enhance-api-openapi.yml
  format: yaml
  label: Mantar Enhance API
  slug: prompeteer-ai-enhance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-enhance-api-openapi.yml
- filename: prompeteer-ai-generate-api-openapi.yml
  format: yaml
  label: Mantar Generate API
  slug: prompeteer-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-generate-api-openapi.yml
- filename: prompeteer-ai-health-api-openapi.yml
  format: yaml
  label: Mantar Health API
  slug: prompeteer-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-health-api-openapi.yml
- filename: prompeteer-ai-score-api-openapi.yml
  format: yaml
  label: Mantar Score API
  slug: prompeteer-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-score-api-openapi.yml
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
  domain: prompeteer.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 10 00:09:53 2027 GMT
  host: prompeteer.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mantar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mantar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mantar
provider_slug: prompeteer-ai
slug: prompeteer-ai-domain-security
source_filename: prompeteer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prompeteer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:09:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prompeteer.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prompeteer-ai/security/prompeteer-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Software-as-a-Service
- Productivity
- Automation
- Business
---
