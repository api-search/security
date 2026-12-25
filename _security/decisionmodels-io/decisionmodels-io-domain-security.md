---
api_specs:
- filename: decisionmodels-io-account-api-openapi.yml
  format: yaml
  label: Decision Models Account API
  slug: decisionmodels-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-account-api-openapi.yml
- filename: decisionmodels-io-api-keys-api-openapi.yml
  format: yaml
  label: Decision Models Api Keys API
  slug: decisionmodels-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-api-keys-api-openapi.yml
- filename: decisionmodels-io-auth-api-openapi.yml
  format: yaml
  label: Decision Models Auth API
  slug: decisionmodels-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-auth-api-openapi.yml
- filename: decisionmodels-io-balance-api-openapi.yml
  format: yaml
  label: Decision Models Balance API
  slug: decisionmodels-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-balance-api-openapi.yml
- filename: decisionmodels-io-billing-api-openapi.yml
  format: yaml
  label: Decision Models Billing API
  slug: decisionmodels-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-billing-api-openapi.yml
- filename: decisionmodels-io-dashboard-api-openapi.yml
  format: yaml
  label: Decision Models Dashboard API
  slug: decisionmodels-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-dashboard-api-openapi.yml
- filename: decisionmodels-io-decisions-api-openapi.yml
  format: yaml
  label: Decision Models Decisions API
  slug: decisionmodels-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-decisions-api-openapi.yml
- filename: decisionmodels-io-dpa-api-openapi.yml
  format: yaml
  label: Decision Models Dpa API
  slug: decisionmodels-io-dpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-dpa-api-openapi.yml
- filename: decisionmodels-io-hosting-api-openapi.yml
  format: yaml
  label: Decision Models Hosting API
  slug: decisionmodels-io-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-hosting-api-openapi.yml
- filename: decisionmodels-io-legal-api-openapi.yml
  format: yaml
  label: Decision Models Legal API
  slug: decisionmodels-io-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-legal-api-openapi.yml
- filename: decisionmodels-io-models-api-openapi.yml
  format: yaml
  label: Decision Models Models API
  slug: decisionmodels-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-models-api-openapi.yml
- filename: decisionmodels-io-multimodal-api-openapi.yml
  format: yaml
  label: Decision Models Multimodal API
  slug: decisionmodels-io-multimodal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-multimodal-api-openapi.yml
- filename: decisionmodels-io-network-api-openapi.yml
  format: yaml
  label: Decision Models Network API
  slug: decisionmodels-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-network-api-openapi.yml
- filename: decisionmodels-io-promo-api-openapi.yml
  format: yaml
  label: Decision Models Promo API
  slug: decisionmodels-io-promo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-promo-api-openapi.yml
- filename: decisionmodels-io-session-api-openapi.yml
  format: yaml
  label: Decision Models Session API
  slug: decisionmodels-io-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-session-api-openapi.yml
- filename: decisionmodels-io-systemone-api-openapi.yml
  format: yaml
  label: Decision Models Systemone API
  slug: decisionmodels-io-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-systemone-api-openapi.yml
- filename: decisionmodels-io-usage-api-openapi.yml
  format: yaml
  label: Decision Models Usage API
  slug: decisionmodels-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-usage-api-openapi.yml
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
  domain: decisionmodels.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 03:37:35 2027 GMT
  host: decisionmodels.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Decision Models Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decision Models, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Decision Models
provider_slug: decisionmodels-io
slug: decisionmodels-io-domain-security
source_filename: decisionmodels-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decisionmodels.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:37:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: decisionmodels.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decisionmodels-io/security/decisionmodels-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Classification
- Content Moderation
- Decision Models
- Machine Learning
- Ticket Routing
- EU Hosted
---
