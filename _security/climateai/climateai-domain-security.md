---
api_specs:
- filename: climateai-platform-swagger.json
  format: json
  label: ClimateAI Platform API
  slug: platform
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/_original/climateai-platform-swagger.json
- filename: climateai-account-api-openapi.yml
  format: yaml
  label: ClimateAI Account API
  slug: climateai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-account-api-openapi.yml
- filename: climateai-account-config-api-openapi.yml
  format: yaml
  label: ClimateAI Account Config API
  slug: climateai-account-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-account-config-api-openapi.yml
- filename: climateai-auth-api-openapi.yml
  format: yaml
  label: ClimateAI Auth API
  slug: climateai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-auth-api-openapi.yml
- filename: climateai-current-v2-api-openapi.yml
  format: yaml
  label: ClimateAI Current (v2) API
  slug: climateai-current-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-current-v2-api-openapi.yml
- filename: climateai-device-api-openapi.yml
  format: yaml
  label: ClimateAI Device API
  slug: climateai-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-device-api-openapi.yml
- filename: climateai-email-api-openapi.yml
  format: yaml
  label: ClimateAI Email API
  slug: climateai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-email-api-openapi.yml
- filename: climateai-legacy-v1-api-openapi.yml
  format: yaml
  label: ClimateAI Legacy (v1) API
  slug: climateai-legacy-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-legacy-v1-api-openapi.yml
- filename: climateai-permission-api-openapi.yml
  format: yaml
  label: ClimateAI Permission API
  slug: climateai-permission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-permission-api-openapi.yml
- filename: climateai-platform-api-openapi.yml
  format: yaml
  label: ClimateAI Platform API
  slug: climateai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-platform-api-openapi.yml
- filename: climateai-product-api-openapi.yml
  format: yaml
  label: ClimateAI Product API
  slug: climateai-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-product-api-openapi.yml
- filename: climateai-report-api-openapi.yml
  format: yaml
  label: ClimateAI Report API
  slug: climateai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-report-api-openapi.yml
- filename: climateai-role-api-openapi.yml
  format: yaml
  label: ClimateAI Role API
  slug: climateai-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-role-api-openapi.yml
- filename: climateai-routing-api-openapi.yml
  format: yaml
  label: ClimateAI Routing API
  slug: climateai-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-routing-api-openapi.yml
- filename: climateai-user-api-openapi.yml
  format: yaml
  label: ClimateAI User API
  slug: climateai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climateai/openapi/climateai-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: climate.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- host: climate.ai
  https: false
  https_record:
    present: false
- host: api-prod.climate.ai
  https: false
  https_record:
    present: false
- cert_expires: Feb 25 08:50:40 2027 GMT
  host: docs.climate.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ClimateAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClimateAI, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ClimateAI
provider_slug: climateai
slug: climateai-domain-security
source_filename: climateai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: climate.ai\n  https_record:\n    present: false\n  https: false\n- host: api-prod.climate.ai\n  https_record:\n    present: false\n  https: false\n- host: docs.climate.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:50:40 2027 GMT\n  hsts: false\ndomains:\n- domain: climate.ai\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/climateai/security/climateai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Weather
- Climate
- Climate Intelligence
- Forecasting
- Agriculture
- Data
- Supply Chain
- Risk Management
- Sustainability
---
