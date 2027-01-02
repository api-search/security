---
api_specs:
- filename: clearvoyance-ai-account-api-openapi.yml
  format: yaml
  label: Clearvoyance Account API
  slug: clearvoyance-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-account-api-openapi.yml
- filename: clearvoyance-ai-accounts-api-openapi.yml
  format: yaml
  label: Clearvoyance Accounts API
  slug: clearvoyance-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-accounts-api-openapi.yml
- filename: clearvoyance-ai-campaigns-api-openapi.yml
  format: yaml
  label: Clearvoyance Campaigns API
  slug: clearvoyance-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-campaigns-api-openapi.yml
- filename: clearvoyance-ai-pricing-api-openapi.yml
  format: yaml
  label: Clearvoyance Pricing API
  slug: clearvoyance-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-pricing-api-openapi.yml
- filename: clearvoyance-ai-surveys-api-openapi.yml
  format: yaml
  label: Clearvoyance Surveys API
  slug: clearvoyance-ai-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-surveys-api-openapi.yml
- filename: clearvoyance-ai-top-ups-api-openapi.yml
  format: yaml
  label: Clearvoyance Top Ups API
  slug: clearvoyance-ai-top-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-top-ups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clearvoyance.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 06:44:15 2027 GMT
  host: clearvoyance.ai
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clearvoyance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearvoyance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clearvoyance
provider_slug: clearvoyance-ai
slug: clearvoyance-ai-domain-security
source_filename: clearvoyance-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearvoyance.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:44:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: clearvoyance.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearvoyance-ai/security/clearvoyance-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Feedback
- Surveys
- NPS
- Artificial Intelligence
- MCP
- Agents
- Voice
---
