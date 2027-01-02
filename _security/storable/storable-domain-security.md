---
api_specs:
- filename: storable-delinquency-auctions-api-openapi.yml
  format: yaml
  label: Storable Delinquency & Auctions API
  slug: storable-delinquency-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-delinquency-auctions-api-openapi.yml
- filename: storable-documents-esign-api-openapi.yml
  format: yaml
  label: Storable Documents & eSign API
  slug: storable-documents-esign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-documents-esign-api-openapi.yml
- filename: storable-gate-access-api-openapi.yml
  format: yaml
  label: Storable Gate Access API
  slug: storable-gate-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-gate-access-api-openapi.yml
- filename: storable-insurance-api-openapi.yml
  format: yaml
  label: Storable Insurance API
  slug: storable-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-insurance-api-openapi.yml
- filename: storable-leads-reservations-api-openapi.yml
  format: yaml
  label: Storable Leads & Reservations API
  slug: storable-leads-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-leads-reservations-api-openapi.yml
- filename: storable-ledgers-payments-api-openapi.yml
  format: yaml
  label: Storable Ledgers & Payments API
  slug: storable-ledgers-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-ledgers-payments-api-openapi.yml
- filename: storable-move-ins-outs-api-openapi.yml
  format: yaml
  label: Storable Move Ins & Outs API
  slug: storable-move-ins-outs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-move-ins-outs-api-openapi.yml
- filename: storable-reporting-api-openapi.yml
  format: yaml
  label: Storable Reporting API
  slug: storable-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-reporting-api-openapi.yml
- filename: storable-tasks-api-openapi.yml
  format: yaml
  label: Storable Tasks API
  slug: storable-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-tasks-api-openapi.yml
- filename: storable-tenants-api-openapi.yml
  format: yaml
  label: Storable Tenants API
  slug: storable-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-tenants-api-openapi.yml
- filename: storable-units-rates-api-openapi.yml
  format: yaml
  label: Storable Units & Rates API
  slug: storable-units-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storable/openapi/storable-units-rates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: storable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: storedgefms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 19:33:27 2027 GMT
  host: www.storable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 00:18:56 2027 GMT
  host: api.storedgefms.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Storable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Storable, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Storable
provider_slug: storable
slug: storable-domain-security
source_filename: storable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.storable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:33:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.storedgefms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:18:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: storable.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: storedgefms.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/storable/security/storable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Self Storage
- Property Management
- Facility Management
- Tenants
- Reservations
- Payments
- Site Link
- storEDGE
- SpareFoot
---
