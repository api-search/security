---
api_specs:
- filename: dpd-group-countries-api-openapi.yml
  format: yaml
  label: DPD Geo Countries API
  slug: geoapi-countries
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-countries-api-openapi.yml
- filename: dpd-group-customers-api-openapi.yml
  format: yaml
  label: DPD Geo Customers API
  slug: geoapi-customers
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-customers-api-openapi.yml
- filename: dpd-group-me-api-openapi.yml
  format: yaml
  label: DPD Geo Me API
  slug: geoapi-me
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-me-api-openapi.yml
- filename: dpd-group-parcels-api-openapi.yml
  format: yaml
  label: DPD Geo Parcels API
  slug: geoapi-parcels
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-parcels-api-openapi.yml
- filename: dpd-group-pickup-orders-api-openapi.yml
  format: yaml
  label: DPD Geo Pickup Orders API
  slug: geoapi-pickup-orders
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-pickup-orders-api-openapi.yml
- filename: dpd-group-shipments-api-openapi.yml
  format: yaml
  label: DPD Geo Shipments API
  slug: geoapi-shipments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-shipments-api-openapi.yml
- filename: dpd-group-shipping-services-api-openapi.yml
  format: yaml
  label: DPD Geo Shipping Services API
  slug: geoapi-shipping-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-shipping-services-api-openapi.yml
- filename: dpd-group-shipping-api-openapi.yml
  format: yaml
  label: DPD META-API Shipment
  slug: meta-api-shipping
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-shipping-api-openapi.yml
- filename: dpd-group-courierordertag-api-openapi.yml
  format: yaml
  label: DPD Group Courier Order Tag API
  slug: dpd-group-courierordertag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-courierordertag-api-openapi.yml
- filename: dpd-group-dropoffpintag-api-openapi.yml
  format: yaml
  label: DPD Group Drop Off Pin Tag API
  slug: dpd-group-dropoffpintag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-dropoffpintag-api-openapi.yml
- filename: dpd-group-labelsprotocolstag-api-openapi.yml
  format: yaml
  label: DPD Group Labels Protocols Tag API
  slug: dpd-group-labelsprotocolstag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-labelsprotocolstag-api-openapi.yml
- filename: dpd-group-packagesparcelstag-api-openapi.yml
  format: yaml
  label: DPD Group Packages Parcels Tag API
  slug: dpd-group-packagesparcelstag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-packagesparcelstag-api-openapi.yml
- filename: dpd-group-postalcodetag-api-openapi.yml
  format: yaml
  label: DPD Group Postal Code Tag API
  slug: dpd-group-postalcodetag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-postalcodetag-api-openapi.yml
- filename: dpd-group-returnparceltag-api-openapi.yml
  format: yaml
  label: DPD Group Return Parcel Tag API
  slug: dpd-group-returnparceltag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpd-group/openapi/dpd-group-returnparceltag-api-openapi.yml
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
  domain: dpd.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dpd.cz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - microsoft
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: www.dpd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: esolutions.dpd.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: geoapi.dpd.cz
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DPD Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DPD Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DPD Group
provider_slug: dpd-group
slug: dpd-group-domain-security
source_filename: dpd-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dpd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: esolutions.dpd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\n- host: geoapi.dpd.cz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dpd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dpd.cz\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dpd-group/security/dpd-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Parcel
- Shipping
- Tracking
- Carrier
---
