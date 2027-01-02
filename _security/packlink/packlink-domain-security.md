---
api_specs:
- filename: packlink-clients-api-openapi.yml
  format: yaml
  label: Packlink Clients API
  slug: packlink-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packlink/openapi/packlink-clients-api-openapi.yml
- filename: packlink-customs-api-openapi.yml
  format: yaml
  label: Packlink Customs API
  slug: packlink-customs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packlink/openapi/packlink-customs-api-openapi.yml
- filename: packlink-integrations-api-openapi.yml
  format: yaml
  label: Packlink Integrations API
  slug: packlink-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packlink/openapi/packlink-integrations-api-openapi.yml
- filename: packlink-locations-api-openapi.yml
  format: yaml
  label: Packlink Locations API
  slug: packlink-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packlink/openapi/packlink-locations-api-openapi.yml
- filename: packlink-services-api-openapi.yml
  format: yaml
  label: Packlink Services API
  slug: packlink-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packlink/openapi/packlink-services-api-openapi.yml
- filename: packlink-shipments-api-openapi.yml
  format: yaml
  label: Packlink Shipments API
  slug: packlink-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packlink/openapi/packlink-shipments-api-openapi.yml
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
  domain: packlink.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 28 22:44:36 2027 GMT
  host: www.packlink.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 13:54:24 2027 GMT
  host: pro.packlink.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 16:06:14 2027 GMT
  host: api.packlink.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Packlink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Packlink, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Packlink
provider_slug: packlink
slug: packlink-domain-security
source_filename: packlink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.packlink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:44:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pro.packlink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:54:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.packlink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:06:14 2027 GMT\n  hsts: null\ndomains:\n- domain: packlink.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/packlink/security/packlink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Shipping
- Logistics
- Parcel Delivery
- Carrier
- Fulfillment
---
