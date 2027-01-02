---
api_specs:
- filename: rever-catalog-api-openapi.yml
  format: yaml
  label: REVER Catalog API
  slug: rever-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-catalog-api-openapi.yml
- filename: rever-exchanges-api-openapi.yml
  format: yaml
  label: REVER Exchanges API
  slug: rever-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-exchanges-api-openapi.yml
- filename: rever-logistics-api-openapi.yml
  format: yaml
  label: REVER Logistics API
  slug: rever-logistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-logistics-api-openapi.yml
- filename: rever-orders-api-openapi.yml
  format: yaml
  label: REVER Orders API
  slug: rever-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-orders-api-openapi.yml
- filename: rever-processes-api-openapi.yml
  format: yaml
  label: REVER Processes API
  slug: rever-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-processes-api-openapi.yml
- filename: rever-return-reasons-api-openapi.yml
  format: yaml
  label: REVER Return Reasons API
  slug: rever-return-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-return-reasons-api-openapi.yml
- filename: rever-settings-api-openapi.yml
  format: yaml
  label: REVER Settings API
  slug: rever-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-settings-api-openapi.yml
- filename: rever-gift-cards-api-openapi.yml
  format: yaml
  label: REVER Gift Cards API
  slug: rever-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-gift-cards-api-openapi.yml
- filename: rever-promo-codes-api-openapi.yml
  format: yaml
  label: REVER Promo Codes API
  slug: rever-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-promo-codes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: itsrever.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  9 07:49:40 2027 GMT
  host: itsrever.com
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
name: REVER Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for REVER, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: REVER
provider_slug: rever
slug: rever-domain-security
source_filename: rever-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itsrever.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:49:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: itsrever.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rever/security/rever-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Returns
- Exchange
- E-Commerce
- Reverse Logistics
- Refunds
- Webhook
- MCP
---
