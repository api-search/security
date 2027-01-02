---
api_specs:
- filename: corelogic-au-rp-inside-auth-example.postman_collection.json
  format: json
  label: CoreLogic Australia Access API
  slug: corelogic-au-access-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-rp-inside-auth-example.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Property Details API
  slug: corelogic-au-property-details-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Property Services API
  slug: corelogic-au-property-services-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Search API
  slug: corelogic-au-search-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia AVM API
  slug: corelogic-au-avm-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Auction API
  slug: corelogic-au-auction-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Statistics API
  slug: corelogic-au-statistics-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Charts API
  slug: corelogic-au-charts-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Property Timeline API
  slug: corelogic-au-property-timeline-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
- filename: corelogic-au-sample-sandbox.postman_collection.json
  format: json
  label: CoreLogic Australia Content API
  slug: corelogic-au-content-api
  spec_type: Postman
  url: https://artifacts.apis.io/corelogic-au/collections/corelogic-au-sample-sandbox.postman_collection.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cotality.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
  - postman
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corelogic.asia
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - microsoft
hosts:
- cert_expires: Feb  2 03:45:37 2027 GMT
  host: www.cotality.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 16 17:01:40 2027 GMT
  host: developer.corelogic.asia
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:50:47 2027 GMT
  host: access.api.cotality.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CoreLogic Australia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoreLogic Australia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CoreLogic Australia
provider_slug: corelogic-au
slug: corelogic-au-domain-security
source_filename: corelogic-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cotality.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:45:37 2027 GMT\n  hsts: false\n- host: developer.corelogic.asia\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 17:01:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: access.api.cotality.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:50:47 2027 GMT\n  hsts: null\ndomains:\n- domain: cotality.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - postman\n  - twilio\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: corelogic.asia\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corelogic-au/security/corelogic-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Australia
- Property Data
- Valuation
- AVM
- PropTech
- Property Listings
- Rentals
- Auction Data
- Commercial Real Estate
- Mortgage
- Land Registry
- Cotality
- RP Data
---
