---
api_specs:
- filename: skillhook-dev-account-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Account API
  slug: skillhook-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-account-api-openapi.yml
- filename: skillhook-dev-billing-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Billing API
  slug: skillhook-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-billing-api-openapi.yml
- filename: skillhook-dev-deliveries-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Deliveries API
  slug: skillhook-dev-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-deliveries-api-openapi.yml
- filename: skillhook-dev-feedback-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Feedback API
  slug: skillhook-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-feedback-api-openapi.yml
- filename: skillhook-dev-jobs-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Jobs API
  slug: skillhook-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-jobs-api-openapi.yml
- filename: skillhook-dev-machines-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Machines API
  slug: skillhook-dev-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-machines-api-openapi.yml
- filename: skillhook-dev-skills-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Skills API
  slug: skillhook-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-skills-api-openapi.yml
- filename: skillhook-dev-support-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Support API
  slug: skillhook-dev-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-support-api-openapi.yml
- filename: skillhook-dev-tools-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Tools API
  slug: skillhook-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skillhook.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 12 23:43:07 2027 GMT
  host: skillhook.dev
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
name: Skillhook Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skillhook Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skillhook Cloud
provider_slug: skillhook-dev
slug: skillhook-dev-domain-security
source_filename: skillhook-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillhook.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:43:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skillhook.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillhook-dev/security/skillhook-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Webhooks
- Agent Skills
- Claude Code
- Codex
- Automation
- MCP
---
