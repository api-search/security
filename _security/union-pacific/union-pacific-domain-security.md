---
api_specs:
- filename: union-pacific-account-api-openapi.yml
  format: yaml
  label: Union Pacific Account API
  slug: union-pacific-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-account-api-openapi.yml
- filename: union-pacific-cases-api-openapi.yml
  format: yaml
  label: Union Pacific Cases API
  slug: union-pacific-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-cases-api-openapi.yml
- filename: union-pacific-equipment-api-openapi.yml
  format: yaml
  label: Union Pacific Equipment API
  slug: union-pacific-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-equipment-api-openapi.yml
- filename: union-pacific-intermodal-api-openapi.yml
  format: yaml
  label: Union Pacific Intermodal API
  slug: union-pacific-intermodal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-intermodal-api-openapi.yml
- filename: union-pacific-location-api-openapi.yml
  format: yaml
  label: Union Pacific Location API
  slug: union-pacific-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-location-api-openapi.yml
- filename: union-pacific-shipment-actions-api-openapi.yml
  format: yaml
  label: Union Pacific Shipment Actions API
  slug: union-pacific-shipment-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-shipment-actions-api-openapi.yml
- filename: union-pacific-shipment-api-openapi.yml
  format: yaml
  label: Union Pacific Shipment API
  slug: union-pacific-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-shipment-api-openapi.yml
- filename: union-pacific-waybill-api-openapi.yml
  format: yaml
  label: Union Pacific Waybill API
  slug: union-pacific-waybill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/union-pacific/openapi/union-pacific-waybill-api-openapi.yml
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
  domain: up.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - webex
hosts:
- cert_expires: Jan 14 23:59:59 2027 GMT
  host: www.up.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.up.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Union Pacific Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Union Pacific, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Union Pacific
provider_slug: union-pacific
slug: union-pacific-domain-security
source_filename: union-pacific-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.up.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.up.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: up.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/union-pacific/security/union-pacific-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Freight
- Railroads
- Shipping
- Trains
- Supply Chain
- Logistics
---
