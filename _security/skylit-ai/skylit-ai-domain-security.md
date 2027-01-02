---
api_specs:
- filename: skylit-ai-account-api-openapi.yml
  format: yaml
  label: Skylit Account API
  slug: skylit-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-account-api-openapi.yml
- filename: skylit-ai-heatmap-api-openapi.yml
  format: yaml
  label: Skylit Heatmap API
  slug: skylit-ai-heatmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-heatmap-api-openapi.yml
- filename: skylit-ai-meta-api-openapi.yml
  format: yaml
  label: Skylit Meta API
  slug: skylit-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-meta-api-openapi.yml
- filename: skylit-ai-tempest-api-openapi.yml
  format: yaml
  label: Skylit Tempest API
  slug: skylit-ai-tempest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-tempest-api-openapi.yml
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
  domain: skylit.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 13:03:26 2027 GMT
  host: www.skylit.ai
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
- cert_expires: Jun 20 09:03:24 2027 GMT
  host: api.skylit.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Skylit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skylit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Skylit
provider_slug: skylit-ai
slug: skylit-ai-domain-security
source_filename: skylit-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skylit.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:03:26 2027 GMT\n  hsts: false\n- host: api.skylit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 09:03:24 2027 GMT\n  hsts: null\ndomains:\n- domain: skylit.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skylit-ai/security/skylit-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fintech
- Artificial Intelligence
- Trading
- Market Data
- Platform
---
