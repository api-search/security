---
api_specs:
- filename: coyote-associated-entities-api-api-openapi.yml
  format: yaml
  label: Coyote Logistics Associated Entities API
  slug: coyote-associated-entities-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-associated-entities-api-api-openapi.yml
- filename: coyote-carrier-available-load-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Carrier - Available Load APIs API
  slug: coyote-carrier-available-load-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-carrier-available-load-apis-api-openapi.yml
- filename: coyote-carrier-booking-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Carrier - Booking APIs API
  slug: coyote-carrier-booking-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-carrier-booking-apis-api-openapi.yml
- filename: coyote-carrier-offer-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Carrier - Offer APIs API
  slug: coyote-carrier-offer-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-carrier-offer-apis-api-openapi.yml
- filename: coyote-document-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Document APIs API
  slug: coyote-document-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-document-apis-api-openapi.yml
- filename: coyote-shipper-quoting-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Shipper - Quoting APIs API
  slug: coyote-shipper-quoting-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-shipper-quoting-apis-api-openapi.yml
- filename: coyote-shipper-shipment-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Shipper - Shipment APIs API
  slug: coyote-shipper-shipment-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-shipper-shipment-apis-api-openapi.yml
- filename: coyote-shipper-tracking-apis-api-openapi.yml
  format: yaml
  label: Coyote Logistics Shipper - Tracking APIs API
  slug: coyote-shipper-tracking-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coyote/openapi/coyote-shipper-tracking-apis-api-openapi.yml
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
  domain: coyote.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Dec 31 19:57:12 2026 GMT
  host: coyote.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 17 11:53:39 2027 GMT
  host: api2-dev.coyote.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 07:32:25 2027 GMT
  host: api.coyote.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coyote Logistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coyote Logistics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Coyote Logistics
provider_slug: coyote
slug: coyote-domain-security
source_filename: coyote-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coyote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 31 19:57:12 2026 GMT\n  hsts: null\n- host: api2-dev.coyote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 11:53:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.coyote.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:32:25 2027 GMT\n  hsts: null\ndomains:\n- domain: coyote.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coyote/security/coyote-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Freight Brokerage
- Logistics
- Truckload
- LTL
- Shipping
- Supply Chain
- freight quotes
- Shipment Tracking
- Load Management
- 3PL
- Customs Brokerage
- Carrier API
- Shipper API
---
