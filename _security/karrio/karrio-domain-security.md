---
api_specs:
- filename: karrio-addresses-api-openapi.yml
  format: yaml
  label: Karrio Addresses API
  slug: karrio-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-addresses-api-openapi.yml
- filename: karrio-auth-api-openapi.yml
  format: yaml
  label: Karrio Auth API
  slug: karrio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-auth-api-openapi.yml
- filename: karrio-batches-api-openapi.yml
  format: yaml
  label: Karrio Batches API
  slug: karrio-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-batches-api-openapi.yml
- filename: karrio-carriers-api-openapi.yml
  format: yaml
  label: Karrio Carriers API
  slug: karrio-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-carriers-api-openapi.yml
- filename: karrio-connections-api-openapi.yml
  format: yaml
  label: Karrio Connections API
  slug: karrio-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-connections-api-openapi.yml
- filename: karrio-documents-api-openapi.yml
  format: yaml
  label: Karrio Documents API
  slug: karrio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-documents-api-openapi.yml
- filename: karrio-manifests-api-openapi.yml
  format: yaml
  label: Karrio Manifests API
  slug: karrio-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-manifests-api-openapi.yml
- filename: karrio-orders-api-openapi.yml
  format: yaml
  label: Karrio Orders API
  slug: karrio-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-orders-api-openapi.yml
- filename: karrio-parcels-api-openapi.yml
  format: yaml
  label: Karrio Parcels API
  slug: karrio-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-parcels-api-openapi.yml
- filename: karrio-pickups-api-openapi.yml
  format: yaml
  label: Karrio Pickups API
  slug: karrio-pickups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-pickups-api-openapi.yml
- filename: karrio-proxy-api-openapi.yml
  format: yaml
  label: Karrio Proxy API
  slug: karrio-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-proxy-api-openapi.yml
- filename: karrio-shipments-api-openapi.yml
  format: yaml
  label: Karrio Shipments API
  slug: karrio-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-shipments-api-openapi.yml
- filename: karrio-trackers-api-openapi.yml
  format: yaml
  label: Karrio Trackers API
  slug: karrio-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-trackers-api-openapi.yml
- filename: karrio-webhooks-api-openapi.yml
  format: yaml
  label: Karrio Webhooks API
  slug: karrio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-webhooks-api-openapi.yml
- filename: karrio-karrio-api-api-openapi.yml
  format: yaml
  label: Karrio Karrio API
  slug: karrio-karrio-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-karrio-api-api-openapi.yml
- filename: karrio-references-api-openapi.yml
  format: yaml
  label: Karrio References API
  slug: karrio-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karrio/openapi/karrio-references-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: karrio.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:12:59 2027 GMT
  host: karrio.io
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
name: Karrio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Karrio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Karrio
provider_slug: karrio
slug: karrio-domain-security
source_filename: karrio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: karrio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:12:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: karrio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/karrio/security/karrio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Shipping
- Logistics
- Label Generation
- Package Tracking
- Carrier
- Fulfillment
- Open Source
- Multi-Carrier
- Ratings
- Webhook
---
