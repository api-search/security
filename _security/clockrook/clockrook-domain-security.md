---
api_specs:
- filename: clockrook-account-api-openapi.yml
  format: yaml
  label: Clockrook Account API
  slug: clockrook-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-account-api-openapi.yml
- filename: clockrook-accounts-api-openapi.yml
  format: yaml
  label: Clockrook Accounts API
  slug: clockrook-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-accounts-api-openapi.yml
- filename: clockrook-jobs-api-openapi.yml
  format: yaml
  label: Clockrook Jobs API
  slug: clockrook-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-jobs-api-openapi.yml
- filename: clockrook-pricing-api-openapi.yml
  format: yaml
  label: Clockrook Pricing API
  slug: clockrook-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-pricing-api-openapi.yml
- filename: clockrook-usage-api-openapi.yml
  format: yaml
  label: Clockrook Usage API
  slug: clockrook-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clockrook.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 30 23:42:17 2027 GMT
  host: clockrook.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clockrook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clockrook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clockrook
provider_slug: clockrook
slug: clockrook-domain-security
source_filename: clockrook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clockrook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:42:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clockrook.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clockrook/security/clockrook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Scheduling
- Cron
- Job
- AI Agents
- Webhook
- Uptime Monitoring
- MCP
---
