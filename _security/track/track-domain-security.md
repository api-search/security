---
api_specs:
- filename: track-accounts-api-openapi.yml
  format: yaml
  label: Track Accounts API
  slug: track-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-accounts-api-openapi.yml
- filename: track-catalogue-api-openapi.yml
  format: yaml
  label: Track Catalogue API
  slug: track-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-catalogue-api-openapi.yml
- filename: track-contracts-api-openapi.yml
  format: yaml
  label: Track Contracts API
  slug: track-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-contracts-api-openapi.yml
- filename: track-expenses-api-openapi.yml
  format: yaml
  label: Track Expenses API
  slug: track-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-expenses-api-openapi.yml
- filename: track-imports-api-openapi.yml
  format: yaml
  label: Track Imports API
  slug: track-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-imports-api-openapi.yml
- filename: track-ledger-api-openapi.yml
  format: yaml
  label: Track Ledger API
  slug: track-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-ledger-api-openapi.yml
- filename: track-payments-api-openapi.yml
  format: yaml
  label: Track Payments API
  slug: track-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-payments-api-openapi.yml
- filename: track-portal-api-openapi.yml
  format: yaml
  label: Track Portal API
  slug: track-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-portal-api-openapi.yml
- filename: track-revenue-api-openapi.yml
  format: yaml
  label: Track Revenue API
  slug: track-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-revenue-api-openapi.yml
- filename: track-open-api-api-openapi.yml
  format: yaml
  label: Track Open API
  slug: track-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/track/openapi/track-open-api-api-openapi.yml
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
  domain: trackroyalty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 00:28:29 2027 GMT
  host: trackroyalty.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 13:36:12 2027 GMT
  host: api.trackroyalty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Track Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Track, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Track
provider_slug: track
slug: track-domain-security
source_filename: track-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trackroyalty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 00:28:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.trackroyalty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:36:12 2027 GMT\n  hsts: null\ndomains:\n- domain: trackroyalty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/track/security/track-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Fintech
- Royalties
- Payments
- Banking
---
