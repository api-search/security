---
api_specs:
- filename: infinia-accounts-api-openapi.yml
  format: yaml
  label: Accounts API
  slug: accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-accounts-api-openapi.yml
- filename: infinia-account-owners-api-openapi.yml
  format: yaml
  label: Infinia Account Owners API
  slug: infinia-account-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-account-owners-api-openapi.yml
- filename: infinia-audits-api-openapi.yml
  format: yaml
  label: Infinia Audits API
  slug: infinia-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-audits-api-openapi.yml
- filename: infinia-bank-account-validation-api-openapi.yml
  format: yaml
  label: Infinia Bank Account Validation API
  slug: infinia-bank-account-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-bank-account-validation-api-openapi.yml
- filename: infinia-cases-api-openapi.yml
  format: yaml
  label: Infinia Cases API
  slug: infinia-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-cases-api-openapi.yml
- filename: infinia-claims-api-openapi.yml
  format: yaml
  label: Infinia Claims API
  slug: infinia-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-claims-api-openapi.yml
- filename: infinia-internal-transfer-fx-api-openapi.yml
  format: yaml
  label: Infinia Internal Transfer & FX API
  slug: infinia-internal-transfer-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-internal-transfer-fx-api-openapi.yml
- filename: infinia-onboarding-api-openapi.yml
  format: yaml
  label: Infinia Onboarding API
  slug: infinia-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-onboarding-api-openapi.yml
- filename: infinia-payins-api-openapi.yml
  format: yaml
  label: Infinia Payins API
  slug: infinia-payins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-payins-api-openapi.yml
- filename: infinia-payouts-api-openapi.yml
  format: yaml
  label: Infinia Payouts API
  slug: infinia-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-payouts-api-openapi.yml
- filename: infinia-troubleshooting-api-openapi.yml
  format: yaml
  label: Infinia Troubleshooting API
  slug: infinia-troubleshooting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-troubleshooting-api-openapi.yml
- filename: infinia-webhooks-api-openapi.yml
  format: yaml
  label: Infinia Webhooks API
  slug: infinia-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: infiniaweb.com
  spf: true
hosts:
- cert_expires: Jun  8 10:14:09 2027 GMT
  host: www.infiniaweb.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infinia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Infinia
provider_slug: infinia
slug: infinia-domain-security
source_filename: infinia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infiniaweb.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  8 10:14:09 2027 GMT\n  hsts: false\ndomains:\n- domain: infiniaweb.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinia/security/infinia-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Payments
- Banking as a Service
- Virtual Accounts
- Cross-Border Payments
- Fintech Infrastructure
- Stablecoins
- Real-Time Payments
---
