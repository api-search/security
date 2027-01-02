---
api_specs:
- filename: shipcloud-addresses-api-openapi.yml
  format: yaml
  label: shipcloud Addresses API
  slug: shipcloud-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-addresses-api-openapi.yml
- filename: shipcloud-carriers-api-openapi.yml
  format: yaml
  label: shipcloud Carriers API
  slug: shipcloud-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-carriers-api-openapi.yml
- filename: shipcloud-default-returns-address-api-openapi.yml
  format: yaml
  label: shipcloud Default Returns Address API
  slug: shipcloud-default-returns-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-default-returns-address-api-openapi.yml
- filename: shipcloud-default-shipping-address-api-openapi.yml
  format: yaml
  label: shipcloud Default Shipping Address API
  slug: shipcloud-default-shipping-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-default-shipping-address-api-openapi.yml
- filename: shipcloud-invoice-address-api-openapi.yml
  format: yaml
  label: shipcloud Invoice Address API
  slug: shipcloud-invoice-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-invoice-address-api-openapi.yml
- filename: shipcloud-manifests-api-openapi.yml
  format: yaml
  label: shipcloud Manifests API
  slug: shipcloud-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-manifests-api-openapi.yml
- filename: shipcloud-me-api-openapi.yml
  format: yaml
  label: shipcloud Me API
  slug: shipcloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-me-api-openapi.yml
- filename: shipcloud-orders-api-openapi.yml
  format: yaml
  label: shipcloud Orders API
  slug: shipcloud-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-orders-api-openapi.yml
- filename: shipcloud-pickup-dropoff-locations-api-openapi.yml
  format: yaml
  label: shipcloud Pickup Dropoff Locations API
  slug: shipcloud-pickup-dropoff-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-pickup-dropoff-locations-api-openapi.yml
- filename: shipcloud-pickup-requests-api-openapi.yml
  format: yaml
  label: shipcloud Pickup Requests API
  slug: shipcloud-pickup-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-pickup-requests-api-openapi.yml
- filename: shipcloud-shipment-quotes-api-openapi.yml
  format: yaml
  label: shipcloud Shipment Quotes API
  slug: shipcloud-shipment-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-shipment-quotes-api-openapi.yml
- filename: shipcloud-shipments-api-openapi.yml
  format: yaml
  label: shipcloud Shipments API
  slug: shipcloud-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-shipments-api-openapi.yml
- filename: shipcloud-trackers-api-openapi.yml
  format: yaml
  label: shipcloud Trackers API
  slug: shipcloud-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-trackers-api-openapi.yml
- filename: shipcloud-webhooks-api-openapi.yml
  format: yaml
  label: shipcloud Webhooks API
  slug: shipcloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipcloud/openapi/shipcloud-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shipcloud.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - slack
hosts:
- host: www.shipcloud.io
  https: false
  https_record:
    present: false
- cert_expires: Jun 17 06:05:10 2027 GMT
  host: developers.shipcloud.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: api.shipcloud.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: shipcloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for shipcloud, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: shipcloud
provider_slug: shipcloud
slug: shipcloud-domain-security
source_filename: shipcloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipcloud.io\n  https_record:\n    present: false\n  https: false\n- host: developers.shipcloud.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 06:05:10 2027 GMT\n  hsts: false\n- host: api.shipcloud.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shipcloud.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipcloud/security/shipcloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shipping
- Logistics
- Carrier
- Labels
- Tracking
- E-Commerce
---
