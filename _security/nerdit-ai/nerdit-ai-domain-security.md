---
api_specs:
- filename: nerdit-ai-account-api-openapi.yml
  format: yaml
  label: Nerdit Account API
  slug: nerdit-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-account-api-openapi.yml
- filename: nerdit-ai-audit-api-openapi.yml
  format: yaml
  label: Nerdit Audit API
  slug: nerdit-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-audit-api-openapi.yml
- filename: nerdit-ai-auth-api-openapi.yml
  format: yaml
  label: Nerdit Auth API
  slug: nerdit-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-auth-api-openapi.yml
- filename: nerdit-ai-billing-api-openapi.yml
  format: yaml
  label: Nerdit Billing API
  slug: nerdit-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-billing-api-openapi.yml
- filename: nerdit-ai-email-api-openapi.yml
  format: yaml
  label: Nerdit Email API
  slug: nerdit-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-email-api-openapi.yml
- filename: nerdit-ai-github-api-openapi.yml
  format: yaml
  label: Nerdit GitHub API
  slug: nerdit-ai-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-github-api-openapi.yml
- filename: nerdit-ai-health-api-openapi.yml
  format: yaml
  label: Nerdit Health API
  slug: nerdit-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-health-api-openapi.yml
- filename: nerdit-ai-link-api-openapi.yml
  format: yaml
  label: Nerdit Link API
  slug: nerdit-ai-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-link-api-openapi.yml
- filename: nerdit-ai-nodes-api-openapi.yml
  format: yaml
  label: Nerdit Nodes API
  slug: nerdit-ai-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-nodes-api-openapi.yml
- filename: nerdit-ai-oauth-api-openapi.yml
  format: yaml
  label: Nerdit OAuth API
  slug: nerdit-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-oauth-api-openapi.yml
- filename: nerdit-ai-projects-api-openapi.yml
  format: yaml
  label: Nerdit Projects API
  slug: nerdit-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-projects-api-openapi.yml
- filename: nerdit-ai-replace-api-openapi.yml
  format: yaml
  label: Nerdit Replace API
  slug: nerdit-ai-replace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-replace-api-openapi.yml
- filename: nerdit-ai-security-api-openapi.yml
  format: yaml
  label: Nerdit Security API
  slug: nerdit-ai-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nerdit-ai/openapi/nerdit-ai-security-api-openapi.yml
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
  domain: nerdit.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 23 18:06:18 2027 GMT
  host: nerdit.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 20:29:00 2027 GMT
  host: docs.nerdit.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 03:17:20 2027 GMT
  host: app.nerdit.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nerdit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nerdit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nerdit
provider_slug: nerdit-ai
slug: nerdit-ai-domain-security
source_filename: nerdit-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nerdit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:06:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nerdit.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:29:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.nerdit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:17:20 2027 GMT\n  hsts: null\ndomains:\n- domain: nerdit.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nerdit-ai/security/nerdit-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cloud
- Platform
- Small Software
- Developer Tools
---
