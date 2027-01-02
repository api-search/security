---
api_specs:
- filename: sanctionsai-dev-dashboard-api-openapi.yml
  format: yaml
  label: Sanctions AI Dashboard API
  slug: sanctionsai-dev-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-dashboard-api-openapi.yml
- filename: sanctionsai-dev-health-api-openapi.yml
  format: yaml
  label: Sanctions AI Health API
  slug: sanctionsai-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-health-api-openapi.yml
- filename: sanctionsai-dev-kya-api-openapi.yml
  format: yaml
  label: Sanctions AI Kya API
  slug: sanctionsai-dev-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-kya-api-openapi.yml
- filename: sanctionsai-dev-risk-api-openapi.yml
  format: yaml
  label: Sanctions AI Risk API
  slug: sanctionsai-dev-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-risk-api-openapi.yml
- filename: sanctionsai-dev-sanctions-api-openapi.yml
  format: yaml
  label: Sanctions AI Sanctions API
  slug: sanctionsai-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-sanctions-api-openapi.yml
- filename: sanctionsai-dev-x402-api-openapi.yml
  format: yaml
  label: Sanctions AI X402 API
  slug: sanctionsai-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sanctionsai.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 11:50:12 2027 GMT
  host: sanctionsai.dev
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
name: Sanctions AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sanctions AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sanctions AI
provider_slug: sanctionsai-dev
slug: sanctionsai-dev-domain-security
source_filename: sanctionsai-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sanctionsai.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:50:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sanctionsai.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sanctionsai-dev/security/sanctionsai-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Payments
- Compliance
- OFAC
- Screening
---
