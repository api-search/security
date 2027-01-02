---
api_specs:
- filename: tradesapi-com-batch-jobs-api-openapi.yml
  format: yaml
  label: TradesAPI Batch Jobs API
  slug: tradesapi-com-batch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-batch-jobs-api-openapi.yml
- filename: tradesapi-com-billing-api-openapi.yml
  format: yaml
  label: TradesAPI Billing API
  slug: tradesapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-billing-api-openapi.yml
- filename: tradesapi-com-export-api-openapi.yml
  format: yaml
  label: TradesAPI Export API
  slug: tradesapi-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-export-api-openapi.yml
- filename: tradesapi-com-health-api-openapi.yml
  format: yaml
  label: TradesAPI Health API
  slug: tradesapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-health-api-openapi.yml
- filename: tradesapi-com-monitoring-api-openapi.yml
  format: yaml
  label: TradesAPI Monitoring API
  slug: tradesapi-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-monitoring-api-openapi.yml
- filename: tradesapi-com-public-api-openapi.yml
  format: yaml
  label: TradesAPI Public API
  slug: tradesapi-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-public-api-openapi.yml
- filename: tradesapi-com-resolve-api-openapi.yml
  format: yaml
  label: TradesAPI Resolve API
  slug: tradesapi-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-resolve-api-openapi.yml
- filename: tradesapi-com-search-api-openapi.yml
  format: yaml
  label: TradesAPI Search API
  slug: tradesapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-search-api-openapi.yml
- filename: tradesapi-com-status-api-openapi.yml
  format: yaml
  label: TradesAPI Status API
  slug: tradesapi-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-status-api-openapi.yml
- filename: tradesapi-com-verify-api-openapi.yml
  format: yaml
  label: TradesAPI Verify API
  slug: tradesapi-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-verify-api-openapi.yml
- filename: tradesapi-com-webhooks-api-openapi.yml
  format: yaml
  label: TradesAPI Webhooks API
  slug: tradesapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tradesapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 11:03:58 2027 GMT
  host: tradesapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:09:38 2027 GMT
  host: www.tradesapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TradesAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradesAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: TradesAPI
provider_slug: tradesapi-com
slug: tradesapi-com-domain-security
source_filename: tradesapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradesapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:03:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.tradesapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:09:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradesapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradesapi-com/security/tradesapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- License Verification
- B2B SaaS
- Monitoring
- Municipal Licensing
- Compliance
- MCP
---
