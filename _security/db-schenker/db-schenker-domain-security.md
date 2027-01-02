---
api_specs:
- filename: db-schenker-deliverypoint-api-openapi.yml
  format: yaml
  label: DB Schenker Delivery Point API
  slug: db-schenker-deliverypoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-deliverypoint-api-openapi.yml
- filename: db-schenker-deliverypoint2-api-openapi.yml
  format: yaml
  label: DB Schenker Delivery Point2 API
  slug: db-schenker-deliverypoint2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-deliverypoint2-api-openapi.yml
- filename: db-schenker-deliverypoint3-api-openapi.yml
  format: yaml
  label: DB Schenker Delivery Point3 API
  slug: db-schenker-deliverypoint3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-deliverypoint3-api-openapi.yml
- filename: db-schenker-deliverypoint4-api-openapi.yml
  format: yaml
  label: DB Schenker Delivery Point4 API
  slug: db-schenker-deliverypoint4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-deliverypoint4-api-openapi.yml
- filename: db-schenker-edi-api-openapi.yml
  format: yaml
  label: DB Schenker Edi API
  slug: db-schenker-edi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-edi-api-openapi.yml
- filename: db-schenker-extendeddeliverypoint-api-openapi.yml
  format: yaml
  label: DB Schenker Extended Delivery Point API
  slug: db-schenker-extendeddeliverypoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-extendeddeliverypoint-api-openapi.yml
- filename: db-schenker-printcode-api-openapi.yml
  format: yaml
  label: DB Schenker Print Code API
  slug: db-schenker-printcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-printcode-api-openapi.yml
- filename: db-schenker-sortingcode-api-openapi.yml
  format: yaml
  label: DB Schenker Sorting Code API
  slug: db-schenker-sortingcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-sortingcode-api-openapi.yml
- filename: db-schenker-trackandtraceadvanced2-api-openapi.yml
  format: yaml
  label: DB Schenker Track And Trace Advanced2 API
  slug: db-schenker-trackandtraceadvanced2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-trackandtraceadvanced2-api-openapi.yml
- filename: db-schenker-trackandtraceboxes-api-openapi.yml
  format: yaml
  label: DB Schenker Track And Trace Boxes API
  slug: db-schenker-trackandtraceboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/db-schenker/openapi/db-schenker-trackandtraceboxes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; account=5eebf8bb650fcf79bd993ca518ff8a28025fc6a106ccc344ec74f0d3fb4c32d5"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dbschenker.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: www.dbschenker.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: parcelservices-se.dbschenker.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DB Schenker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DB Schenker, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DB Schenker
provider_slug: db-schenker
slug: db-schenker-domain-security
source_filename: db-schenker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dbschenker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: parcelservices-se.dbschenker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dbschenker.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; account=5eebf8bb650fcf79bd993ca518ff8a28025fc6a106ccc344ec74f0d3fb4c32d5\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - microsoft\n  - miro\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/db-schenker/security/db-schenker-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Supply Chain
- Germany
- Freight Forwarding
- Parcel
- Track and Trace
- Customs
- Air Cargo
- Ocean Freight
- Contract Logistics
- EDI
- Freight
---
