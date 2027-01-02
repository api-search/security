---
api_specs:
- filename: siphox-health-biomarkers-api-openapi.yml
  format: yaml
  label: SiPhox Health Biomarkers API
  slug: siphox-health-biomarkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-biomarkers-api-openapi.yml
- filename: siphox-health-credits-api-openapi.yml
  format: yaml
  label: SiPhox Health Credits API
  slug: siphox-health-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-credits-api-openapi.yml
- filename: siphox-health-customers-api-openapi.yml
  format: yaml
  label: SiPhox Health Customers API
  slug: siphox-health-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-customers-api-openapi.yml
- filename: siphox-health-kits-api-openapi.yml
  format: yaml
  label: SiPhox Health Kits API
  slug: siphox-health-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-kits-api-openapi.yml
- filename: siphox-health-orders-api-openapi.yml
  format: yaml
  label: SiPhox Health Orders API
  slug: siphox-health-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-orders-api-openapi.yml
- filename: siphox-health-public-api-api-openapi.yml
  format: yaml
  label: SiPhox Health Public API
  slug: siphox-health-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-public-api-api-openapi.yml
- filename: siphox-health-reports-api-openapi.yml
  format: yaml
  label: SiPhox Health Reports API
  slug: siphox-health-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-reports-api-openapi.yml
- filename: siphox-health-sai-chats-api-openapi.yml
  format: yaml
  label: SiPhox Health SAI Chats API
  slug: siphox-health-sai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sai-chats-api-openapi.yml
- filename: siphox-health-sai-settings-api-openapi.yml
  format: yaml
  label: SiPhox Health SAI Settings API
  slug: siphox-health-sai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sai-settings-api-openapi.yml
- filename: siphox-health-sai-upsells-api-openapi.yml
  format: yaml
  label: SiPhox Health SAI Upsells API
  slug: siphox-health-sai-upsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sai-upsells-api-openapi.yml
- filename: siphox-health-sandbox-api-openapi.yml
  format: yaml
  label: SiPhox Health Sandbox API
  slug: siphox-health-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-sandbox-api-openapi.yml
- filename: siphox-health-webhooks-api-openapi.yml
  format: yaml
  label: SiPhox Health Webhooks API
  slug: siphox-health-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siphox-health/openapi/siphox-health-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: siphoxhealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 29 14:12:44 2027 GMT
  host: www.siphoxhealth.com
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
name: SiPhox Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SiPhox Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SiPhox Health
provider_slug: siphox-health
slug: siphox-health-domain-security
source_filename: siphox-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.siphoxhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:12:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: siphoxhealth.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siphox-health/security/siphox-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Blood Testing
- Diagnostics
- Lab Testing
- Biomarkers
- Digital Health
- Wearables
- White Label
- Webhook
---
