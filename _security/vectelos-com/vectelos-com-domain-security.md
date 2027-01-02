---
api_specs:
- filename: vectelos-com-account-api-openapi.yml
  format: yaml
  label: Vectelos Account API
  slug: vectelos-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-account-api-openapi.yml
- filename: vectelos-com-accuracy-feedback-api-openapi.yml
  format: yaml
  label: Vectelos Accuracy Feedback API
  slug: vectelos-com-accuracy-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-accuracy-feedback-api-openapi.yml
- filename: vectelos-com-async-job-status-results-api-openapi.yml
  format: yaml
  label: Vectelos Async Job Status & Results API
  slug: vectelos-com-async-job-status-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-async-job-status-results-api-openapi.yml
- filename: vectelos-com-authentication-api-keys-api-openapi.yml
  format: yaml
  label: Vectelos Authentication & API Keys API
  slug: vectelos-com-authentication-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-authentication-api-keys-api-openapi.yml
- filename: vectelos-com-billing-subscriptions-api-openapi.yml
  format: yaml
  label: Vectelos Billing & Subscriptions API
  slug: vectelos-com-billing-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-billing-subscriptions-api-openapi.yml
- filename: vectelos-com-document-tariff-analysis-auditing-api-openapi.yml
  format: yaml
  label: Vectelos Document Tariff Analysis & Auditing API
  slug: vectelos-com-document-tariff-analysis-auditing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-document-tariff-analysis-auditing-api-openapi.yml
- filename: vectelos-com-health-api-openapi.yml
  format: yaml
  label: Vectelos Health API
  slug: vectelos-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-health-api-openapi.yml
- filename: vectelos-com-root-api-openapi.yml
  format: yaml
  label: Vectelos Root API
  slug: vectelos-com-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-root-api-openapi.yml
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
  domain: vectelos.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 21:07:20 2027 GMT
  host: vectelos.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 12:58:04 2027 GMT
  host: api.vectelos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vectelos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vectelos, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vectelos
provider_slug: vectelos-com
slug: vectelos-com-domain-security
source_filename: vectelos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vectelos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:07:20 2027 GMT\n  hsts: false\n- host: api.vectelos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:58:04 2027 GMT\n  hsts: null\ndomains:\n- domain: vectelos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectelos-com/security/vectelos-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Customs
- Tariffs
- Trade Compliance
- Import
---
