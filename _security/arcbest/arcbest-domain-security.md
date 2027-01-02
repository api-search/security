---
api_specs:
- filename: arcbest-pickups-api-openapi.yml
  format: yaml
  label: ArcBest Pickups API
  slug: arcbest-pickups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-pickups-api-openapi.yml
- filename: arcbest-rates-api-openapi.yml
  format: yaml
  label: ArcBest Rates API
  slug: arcbest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-rates-api-openapi.yml
- filename: arcbest-shipments-api-openapi.yml
  format: yaml
  label: ArcBest Shipments API
  slug: arcbest-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-shipments-api-openapi.yml
- filename: arcbest-tracking-api-openapi.yml
  format: yaml
  label: ArcBest Tracking API
  slug: arcbest-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-tracking-api-openapi.yml
- filename: arcbest-authorize-api-openapi.yml
  format: yaml
  label: ArcBest Authorize API
  slug: arcbest-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-authorize-api-openapi.yml
- filename: arcbest-booking-api-openapi.yml
  format: yaml
  label: ArcBest Booking API
  slug: arcbest-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-booking-api-openapi.yml
- filename: arcbest-order-api-openapi.yml
  format: yaml
  label: ArcBest Order API
  slug: arcbest-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-order-api-openapi.yml
- filename: arcbest-quote-api-openapi.yml
  format: yaml
  label: ArcBest Quote API
  slug: arcbest-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-quote-api-openapi.yml
- filename: arcbest-quotes-api-openapi.yml
  format: yaml
  label: ArcBest Quotes API
  slug: arcbest-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcbest/openapi/arcbest-quotes-api-openapi.yml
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
  domain: arcb.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Feb 15 17:08:07 2027 GMT
  host: arcb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 17:02:42 2027 GMT
  host: api.arcb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  4 17:00:35 2027 GMT
  host: test.api.arcb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ArcBest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ArcBest, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ArcBest
provider_slug: arcbest
slug: arcbest-domain-security
source_filename: arcbest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 17:08:07 2027 GMT\n  hsts: false\n- host: api.arcb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 17:02:42 2027 GMT\n  hsts: null\n- host: test.api.arcb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:00:35 2027 GMT\n  hsts: null\ndomains:\n- domain: arcb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcbest/security/arcbest-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Freight
- LTL
- Supply Chain
- Shipping
- Transportation
- Expedite
- Truckload
- EDI
- Bill of Lading
- Rate Quote
- Shipment Tracking
---
