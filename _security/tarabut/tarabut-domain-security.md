---
api_specs:
- filename: tarabut-access-token-api-openapi.yml
  format: yaml
  label: Tarabut Access Token API
  slug: tarabut-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-access-token-api-openapi.yml
- filename: tarabut-balance-insights-api-openapi.yml
  format: yaml
  label: Tarabut Balance Insights API
  slug: tarabut-balance-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-balance-insights-api-openapi.yml
- filename: tarabut-categorisation-api-openapi.yml
  format: yaml
  label: Tarabut Categorisation API
  slug: tarabut-categorisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-categorisation-api-openapi.yml
- filename: tarabut-connect-api-openapi.yml
  format: yaml
  label: Tarabut Connect API
  slug: tarabut-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-connect-api-openapi.yml
- filename: tarabut-default-api-openapi.yml
  format: yaml
  label: Tarabut Default API
  slug: tarabut-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-default-api-openapi.yml
- filename: tarabut-income-insights-api-openapi.yml
  format: yaml
  label: Tarabut Income Insights API
  slug: tarabut-income-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-income-insights-api-openapi.yml
- filename: tarabut-risk-api-openapi.yml
  format: yaml
  label: Tarabut Risk API
  slug: tarabut-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-risk-api-openapi.yml
- filename: tarabut-salary-check-api-openapi.yml
  format: yaml
  label: Tarabut Salary Check API
  slug: tarabut-salary-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-salary-check-api-openapi.yml
- filename: tarabut-spending-insights-api-openapi.yml
  format: yaml
  label: Tarabut Spending Insights API
  slug: tarabut-spending-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-spending-insights-api-openapi.yml
- filename: tarabut-transaction-insights-api-openapi.yml
  format: yaml
  label: Tarabut Transaction Insights API
  slug: tarabut-transaction-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-transaction-insights-api-openapi.yml
- filename: tarabut-verification-api-openapi.yml
  format: yaml
  label: Tarabut Verification API
  slug: tarabut-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tarabut.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  6 23:20:28 2027 GMT
  host: www.tarabut.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tarabut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tarabut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tarabut
provider_slug: tarabut
slug: tarabut-domain-security
source_filename: tarabut-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tarabut.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:20:28 2027 GMT\n  hsts: null\ndomains:\n- domain: tarabut.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tarabut/security/tarabut-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
