---
api_specs:
- filename: culqi-cards-api-openapi.yml
  format: yaml
  label: Culqi Cards API
  slug: culqi-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-cards-api-openapi.yml
- filename: culqi-charges-api-openapi.yml
  format: yaml
  label: Culqi Charges API
  slug: culqi-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-charges-api-openapi.yml
- filename: culqi-customers-api-openapi.yml
  format: yaml
  label: Culqi Customers API
  slug: culqi-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-customers-api-openapi.yml
- filename: culqi-events-api-openapi.yml
  format: yaml
  label: Culqi Events API
  slug: culqi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-events-api-openapi.yml
- filename: culqi-iins-api-openapi.yml
  format: yaml
  label: Culqi Iins API
  slug: culqi-iins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-iins-api-openapi.yml
- filename: culqi-orders-api-openapi.yml
  format: yaml
  label: Culqi Orders API
  slug: culqi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-orders-api-openapi.yml
- filename: culqi-plans-api-openapi.yml
  format: yaml
  label: Culqi Plans API
  slug: culqi-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-plans-api-openapi.yml
- filename: culqi-refunds-api-openapi.yml
  format: yaml
  label: Culqi Refunds API
  slug: culqi-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-refunds-api-openapi.yml
- filename: culqi-subscriptions-api-openapi.yml
  format: yaml
  label: Culqi Subscriptions API
  slug: culqi-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-subscriptions-api-openapi.yml
- filename: culqi-tokens-api-openapi.yml
  format: yaml
  label: Culqi Tokens API
  slug: culqi-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-tokens-api-openapi.yml
- filename: culqi-transfers-api-openapi.yml
  format: yaml
  label: Culqi Transfers API
  slug: culqi-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-transfers-api-openapi.yml
- filename: culqi-3-ds-api-openapi.yml
  format: yaml
  label: Culqi 3 DS API
  slug: culqi-3-ds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culqi/openapi/culqi-3-ds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: culqi.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: culqi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: docs.culqi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: secure.culqi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Culqi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Culqi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Culqi
provider_slug: culqi
slug: culqi-domain-security
source_filename: culqi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: culqi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: false\n- host: docs.culqi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\n- host: secure.culqi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: culqi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/culqi/security/culqi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Payment Gateway
- Fintech
- Peru
- Latin America
- Cards
- Yape
---
