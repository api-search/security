---
api_specs:
- filename: zen-mode-io-activity-api-openapi.yml
  format: yaml
  label: ZenMode Activity API
  slug: zen-mode-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-activity-api-openapi.yml
- filename: zen-mode-io-analytics-api-openapi.yml
  format: yaml
  label: ZenMode Analytics API
  slug: zen-mode-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-analytics-api-openapi.yml
- filename: zen-mode-io-conversations-api-openapi.yml
  format: yaml
  label: ZenMode Conversations API
  slug: zen-mode-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-conversations-api-openapi.yml
- filename: zen-mode-io-leads-api-openapi.yml
  format: yaml
  label: ZenMode Leads API
  slug: zen-mode-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-leads-api-openapi.yml
- filename: zen-mode-io-status-api-openapi.yml
  format: yaml
  label: ZenMode Status API
  slug: zen-mode-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-status-api-openapi.yml
- filename: zen-mode-io-suppressions-api-openapi.yml
  format: yaml
  label: ZenMode Suppressions API
  slug: zen-mode-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-suppressions-api-openapi.yml
- filename: zen-mode-io-tasks-api-openapi.yml
  format: yaml
  label: ZenMode Tasks API
  slug: zen-mode-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-tasks-api-openapi.yml
- filename: zen-mode-io-webhooks-api-openapi.yml
  format: yaml
  label: ZenMode Webhooks API
  slug: zen-mode-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: zen-mode.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Jan 23 14:29:22 2027 GMT
  host: www.zen-mode.io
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
name: ZenMode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZenMode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ZenMode
provider_slug: zen-mode-io
slug: zen-mode-io-domain-security
source_filename: zen-mode-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zen-mode.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:29:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zen-mode.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zen-mode-io/security/zen-mode-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Automation
- Sales
- LinkedIn
- Artificial Intelligence
- Software-as-a-Service
- Marketing
---
