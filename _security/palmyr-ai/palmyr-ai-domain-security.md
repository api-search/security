---
api_specs:
- filename: palmyr-ai-cards-api-openapi.yml
  format: yaml
  label: Palmyr Cards API
  slug: palmyr-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-cards-api-openapi.yml
- filename: palmyr-ai-communications-api-openapi.yml
  format: yaml
  label: Palmyr Communications API
  slug: palmyr-ai-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-communications-api-openapi.yml
- filename: palmyr-ai-compute-api-openapi.yml
  format: yaml
  label: Palmyr Compute API
  slug: palmyr-ai-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-compute-api-openapi.yml
- filename: palmyr-ai-domains-api-openapi.yml
  format: yaml
  label: Palmyr Domains API
  slug: palmyr-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-domains-api-openapi.yml
- filename: palmyr-ai-email-api-openapi.yml
  format: yaml
  label: Palmyr Email API
  slug: palmyr-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-email-api-openapi.yml
- filename: palmyr-ai-free-api-openapi.yml
  format: yaml
  label: Palmyr Free API
  slug: palmyr-ai-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-free-api-openapi.yml
- filename: palmyr-ai-orchestration-api-openapi.yml
  format: yaml
  label: Palmyr Orchestration API
  slug: palmyr-ai-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-orchestration-api-openapi.yml
- filename: palmyr-ai-phone-api-openapi.yml
  format: yaml
  label: Palmyr Phone API
  slug: palmyr-ai-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-phone-api-openapi.yml
- filename: palmyr-ai-social-api-openapi.yml
  format: yaml
  label: Palmyr Social API
  slug: palmyr-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmyr-ai/openapi/palmyr-ai-social-api-openapi.yml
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
  domain: palmyr.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 15:59:37 2027 GMT
  host: palmyr.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 16 02:05:55 2027 GMT
  host: docs.palmyr.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Palmyr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Palmyr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Palmyr
provider_slug: palmyr-ai
slug: palmyr-ai-domain-security
source_filename: palmyr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: palmyr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:59:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.palmyr.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:05:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: palmyr.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/palmyr-ai/security/palmyr-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Infrastructure
- Autonomous Agents
- Payments
- USDC
---
