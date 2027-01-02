---
api_specs:
- filename: ki-insurance-administration-api-openapi.yml
  format: yaml
  label: Ki Insurance Administration API
  slug: ki-insurance-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-administration-api-openapi.yml
- filename: ki-insurance-broking-houses-api-openapi.yml
  format: yaml
  label: Ki Insurance Broking Houses API
  slug: ki-insurance-broking-houses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-broking-houses-api-openapi.yml
- filename: ki-insurance-classes-of-business-api-openapi.yml
  format: yaml
  label: Ki Insurance Classes of Business API
  slug: ki-insurance-classes-of-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-classes-of-business-api-openapi.yml
- filename: ki-insurance-configuration-api-openapi.yml
  format: yaml
  label: Ki Insurance Configuration API
  slug: ki-insurance-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-configuration-api-openapi.yml
- filename: ki-insurance-dashboard-api-openapi.yml
  format: yaml
  label: Ki Insurance Dashboard API
  slug: ki-insurance-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-dashboard-api-openapi.yml
- filename: ki-insurance-facilities-api-openapi.yml
  format: yaml
  label: Ki Insurance Facilities API
  slug: ki-insurance-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-facilities-api-openapi.yml
- filename: ki-insurance-indications-api-openapi.yml
  format: yaml
  label: Ki Insurance Indications API
  slug: ki-insurance-indications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-indications-api-openapi.yml
- filename: ki-insurance-leads-api-openapi.yml
  format: yaml
  label: Ki Insurance Leads API
  slug: ki-insurance-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-leads-api-openapi.yml
- filename: ki-insurance-market-leaders-api-openapi.yml
  format: yaml
  label: Ki Insurance Market Leaders API
  slug: ki-insurance-market-leaders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-market-leaders-api-openapi.yml
- filename: ki-insurance-master-data-api-openapi.yml
  format: yaml
  label: Ki Insurance Master Data API
  slug: ki-insurance-master-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-master-data-api-openapi.yml
- filename: ki-insurance-pipeline-api-openapi.yml
  format: yaml
  label: Ki Insurance Pipeline API
  slug: ki-insurance-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-pipeline-api-openapi.yml
- filename: ki-insurance-quotes-api-openapi.yml
  format: yaml
  label: Ki Insurance Quotes API
  slug: ki-insurance-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-quotes-api-openapi.yml
- filename: ki-insurance-risk-codes-api-openapi.yml
  format: yaml
  label: Ki Insurance Risk Codes API
  slug: ki-insurance-risk-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-risk-codes-api-openapi.yml
- filename: ki-insurance-schedule-of-values-api-openapi.yml
  format: yaml
  label: Ki Insurance Schedule of Values API
  slug: ki-insurance-schedule-of-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-schedule-of-values-api-openapi.yml
- filename: ki-insurance-slip-extraction-api-openapi.yml
  format: yaml
  label: Ki Insurance Slip Extraction API
  slug: ki-insurance-slip-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-slip-extraction-api-openapi.yml
- filename: ki-insurance-support-api-openapi.yml
  format: yaml
  label: Ki Insurance Support API
  slug: ki-insurance-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-support-api-openapi.yml
- filename: ki-insurance-telemetry-api-openapi.yml
  format: yaml
  label: Ki Insurance Telemetry API
  slug: ki-insurance-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-telemetry-api-openapi.yml
- filename: ki-insurance-users-api-openapi.yml
  format: yaml
  label: Ki Insurance Users API
  slug: ki-insurance-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ki-insurance/openapi/ki-insurance-users-api-openapi.yml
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
  domain: ki-insurance.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Feb 23 08:58:43 2027 GMT
  host: ki-insurance.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 03:09:51 2027 GMT
  host: app.ki-insurance.com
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
name: Ki Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ki Insurance, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ki Insurance
provider_slug: ki-insurance
slug: ki-insurance-domain-security
source_filename: ki-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ki-insurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:58:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.ki-insurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:09:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ki-insurance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ki-insurance/security/ki-insurance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- United Kingdom
- Lloyd's of London
- Specialty Insurance
- Property and Casualty
- Underwriting
- Insurtech
- Brokerage
- Algorithmic Underwriting
- Reinsurance
---
