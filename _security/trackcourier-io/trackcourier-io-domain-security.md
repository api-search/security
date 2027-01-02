---
api_specs:
- filename: trackcourier-io-couriers-api-openapi.yml
  format: yaml
  label: TrackCourier.io Couriers API
  slug: trackcourier-io-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-couriers-api-openapi.yml
- filename: trackcourier-io-tracking-api-openapi.yml
  format: yaml
  label: TrackCourier.io Tracking API
  slug: trackcourier-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-tracking-api-openapi.yml
- filename: trackcourier-io-webhooks-api-openapi.yml
  format: yaml
  label: TrackCourier.io Webhooks API
  slug: trackcourier-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trackcourier.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 14:45:33 2027 GMT
  host: api.trackcourier.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TrackCourier.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrackCourier.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TrackCourier.io
provider_slug: trackcourier-io
slug: trackcourier-io-domain-security
source_filename: trackcourier-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.trackcourier.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:45:33 2027 GMT\n  hsts: null\ndomains:\n- domain: trackcourier.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trackcourier-io/security/trackcourier-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Shipment Tracking
- Tracking API
- Logistics
- Tracking History
- Couriers
- Proof of Delivery
- Webhook
- India
---
