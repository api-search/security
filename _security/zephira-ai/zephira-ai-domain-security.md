---
api_specs:
- filename: zephira-ai-company-identity-api-openapi.yml
  format: yaml
  label: Zephira Company identity API
  slug: zephira-ai-company-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-company-identity-api-openapi.yml
- filename: zephira-ai-complete-profile-api-openapi.yml
  format: yaml
  label: Zephira Complete profile API
  slug: zephira-ai-complete-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-complete-profile-api-openapi.yml
- filename: zephira-ai-financials-api-openapi.yml
  format: yaml
  label: Zephira Financials API
  slug: zephira-ai-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-financials-api-openapi.yml
- filename: zephira-ai-people-ownership-api-openapi.yml
  format: yaml
  label: Zephira People & ownership API
  slug: zephira-ai-people-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-people-ownership-api-openapi.yml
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
  domain: zephira.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 14 04:56:52 2027 GMT
  host: zephira.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 08:37:05 2027 GMT
  host: dashboard.zephira.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zephira Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zephira, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zephira
provider_slug: zephira-ai
slug: zephira-ai-domain-security
source_filename: zephira-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zephira.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:56:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dashboard.zephira.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:37:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zephira.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zephira-ai/security/zephira-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Finance
- Real-Time
---
