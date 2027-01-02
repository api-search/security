---
api_specs:
- filename: finatic-dev-account-grants-api-openapi.yml
  format: yaml
  label: Finatic Account Grants API
  slug: finatic-dev-account-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-account-grants-api-openapi.yml
- filename: finatic-dev-accounts-api-openapi.yml
  format: yaml
  label: Finatic Accounts API
  slug: finatic-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-accounts-api-openapi.yml
- filename: finatic-dev-integrations-api-openapi.yml
  format: yaml
  label: Finatic Integrations API
  slug: finatic-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-integrations-api-openapi.yml
- filename: finatic-dev-market-data-api-openapi.yml
  format: yaml
  label: Finatic Market Data API
  slug: finatic-dev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-market-data-api-openapi.yml
- filename: finatic-dev-portal-api-openapi.yml
  format: yaml
  label: Finatic Portal API
  slug: finatic-dev-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-portal-api-openapi.yml
- filename: finatic-dev-realtime-api-openapi.yml
  format: yaml
  label: Finatic Realtime API
  slug: finatic-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-realtime-api-openapi.yml
- filename: finatic-dev-session-api-openapi.yml
  format: yaml
  label: Finatic Session API
  slug: finatic-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-session-api-openapi.yml
- filename: finatic-dev-sessions-api-openapi.yml
  format: yaml
  label: Finatic Sessions API
  slug: finatic-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-sessions-api-openapi.yml
- filename: finatic-dev-user-lifecycle-api-openapi.yml
  format: yaml
  label: Finatic User Lifecycle API
  slug: finatic-dev-user-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-user-lifecycle-api-openapi.yml
- filename: finatic-dev-webhooks-api-openapi.yml
  format: yaml
  label: Finatic Webhooks API
  slug: finatic-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finatic.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 17 03:53:11 2027 GMT
  host: finatic.dev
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
name: Finatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finatic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Finatic
provider_slug: finatic-dev
slug: finatic-dev-domain-security
source_filename: finatic-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finatic.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:53:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: finatic.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finatic-dev/security/finatic-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Brokerage
- Fintech
- Trading
---
