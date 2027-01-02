---
api_specs:
- filename: parcelperform-analytics-api-openapi.yml
  format: yaml
  label: Parcel Perform Analytics API
  slug: parcelperform-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-analytics-api-openapi.yml
- filename: parcelperform-authentication-api-openapi.yml
  format: yaml
  label: Parcel Perform Authentication API
  slug: parcelperform-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-authentication-api-openapi.yml
- filename: parcelperform-couriers-api-openapi.yml
  format: yaml
  label: Parcel Perform Couriers API
  slug: parcelperform-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-couriers-api-openapi.yml
- filename: parcelperform-returns-api-openapi.yml
  format: yaml
  label: Parcel Perform Returns API
  slug: parcelperform-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-returns-api-openapi.yml
- filename: parcelperform-shipments-api-openapi.yml
  format: yaml
  label: Parcel Perform Shipments API
  slug: parcelperform-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-shipments-api-openapi.yml
- filename: parcelperform-tracking-events-api-openapi.yml
  format: yaml
  label: Parcel Perform Tracking Events API
  slug: parcelperform-tracking-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-tracking-events-api-openapi.yml
- filename: parcelperform-webhooks-api-openapi.yml
  format: yaml
  label: Parcel Perform Webhooks API
  slug: parcelperform-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelperform/openapi/parcelperform-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parcelperform.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: www.parcelperform.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: developers.parcelperform.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: api.parcelperform.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Parcel Perform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parcel Perform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Parcel Perform
provider_slug: parcelperform
slug: parcelperform-domain-security
source_filename: parcelperform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parcelperform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.parcelperform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.parcelperform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: parcelperform.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/parcelperform/security/parcelperform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Shipment Tracking
- Post-Purchase
- Delivery Experience
- Returns
- E-Commerce
---
